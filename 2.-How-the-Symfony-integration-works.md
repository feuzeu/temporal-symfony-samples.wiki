Implementing a workflow in these Symfony applications requires to define interfaces, classes and facades (with the [https://github.com/lagdo/symfony-facades](https://github.com/lagdo/symfony-facades) package), resp. for workflows and activities, together with their respective options.

We are using facades here because using the Symfony dependency injection with the Temporal PHP SDK is more complex and error-prone.

### Workflows and activities

The interfaces and classes for the workflows and activities are the basic units when working with Temporal.
Many examples of these can be found in the [Temporal PHP SDK sampes](https://github.com/temporalio/samples-php) repo.

In the Symfony applications, the workflow, child workflow and activity classes are located in the `src\Workflow\Service\Workflow`, `src\Workflow\Service\ChildWorkflow` and `src\Workflow\Service\Activity` subdirs. Of course, their namespaces are changed accordingly.
They must be tagged resp. with `temporal.service.workflow`, temporal.service.workflow.child` and `temporal.service.activity` in the Symfony service container, so they are automatically registered to the Temporal server.

### Stubs and facades

When a workflow or an activity function is called, the Temporal library actually uses a proxy class to forward the call to its server, which will in turn forward the same call to an available worker.

These proxy classes are called `stubs`.

It can be supposed that they implement the interfaces of the workflows and activities they are proxying, althougth they actually do not. That's why the Symfony dependency injection cannot be used to inject a stub where a workflow or an activity interface is required.

As a consequence, a [facade](https://github.com/lagdo/symfony-facades) is used anytime a call to a workflow or an activity function needs to be made.
That means:
- When a workflow is started or called in the `workflow-api` app.
- When an activity is called or a child workflow started in the `workflow-worker` app.

In summary, a facade will use a workflow or activity interface as service identifier, and forward its calls to a Temporal stub that it has picked in the Symfony service container.

The workflow, child workflow and activity facades are also located in the `src\Workflow\Service\Workflow`, `src\Workflow\Service\ChildWorkflow` and `src\Workflow\Service\Activity` subdirs. 
They must also be tagged resp. with `temporal.service.workflow`, `temporal.service.workflow.child` and `temporal.service.activity`, so the corresponding stubs are automatically registered in the Symfony service container.

### Options and attributes

With Temporal, the options of a workflow or an activity function are defined when making the call to the server.
In this case, that also means when making a call to a stub using a facade.

In the Symfony apps, the workflow and activity options are defined in the `config/temporal/services.yaml` config file.

```yaml
    moneyBatchWorkflowOptions:
        class: 'Temporal\Client\WorkflowOptions'
        factory: ['App\Temporal\Factory\WorkflowFactory', 'moneyBatchOptions']
```

```php
namespace App\Temporal\Factory;

use Carbon\CarbonInterval;
use Temporal\Client\WorkflowOptions;

class WorkflowFactory
{
    public static function moneyBatchOptions(string $workflowTaskQueue): WorkflowOptions
    {
        return WorkflowOptions::new()
            ->withTaskQueue($workflowTaskQueue)
            ->withWorkflowExecutionTimeout(CarbonInterval::hour());
    }
}
```

The options are then applied to a stub (or a facade) using an attribute on the corresponding interface.

```php
namespace App\Workflow\Service\Workflow\MoneyBatch;

use App\Temporal\Attribute\WorkflowOptions;
use Temporal\Workflow\WorkflowInterface;

#[WorkflowInterface]
#[WorkflowOptions(serviceId: "moneyBatchWorkflowOptions")]
interface MoneyBatchWorkflowInterface
{
    //
}
```

Three classes are defined for attributes:
- `App\Temporal\Attribute\WorkflowOptions` for workflow options
- `App\Temporal\Attribute\ChildWorkflowOptions` for child workflow options.
- `App\Temporal\Attribute\ActivityOptions` for activity options
