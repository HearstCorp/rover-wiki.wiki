When a resource is created, changed, or deleted, Rover publishes a notification to that resource's SNS topic. Services that want to post-process new and changed Rover content can subscribe SQS queues to these SNS topics and poll them using [DispatchR](https://github.com/Hearst-Hatchery/dispatchr).

![Bark data flow](https://cloud.githubusercontent.com/assets/4787/22316020/402b4442-e338-11e6-9d1e-5d2c81ca19a5.png)
