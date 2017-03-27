Rover sends an SNS notification to a model's topic whenever it is saved. For example, calling Rover like
```sh
curl -sk -X PATCH -d '{"title": "New Title"}' -H 'Content-Type: application/json' \
  https://rover.mediaos.hearst.io/v2/videos/46ed3231-f46a-421f-bb51-34a0fbeab989
```
will result in any subscriber to the Video model's topic getting a message like
```json
{
  "type": "Video",
  "action": "update",
  "resource": {"title": "New Title"},
  "id": "46ed3231-f46a-421f-bb51-34a0fbeab989"
}
```

So other services can post-process new and changed Rover resources by subscribing SQS queues to these topics, rather than by querying Rover periodically.

![bark data flow w rq - bark data flow-4](https://cloud.githubusercontent.com/assets/4787/24060050/daa6cc28-0b27-11e7-8c5c-a95f6ffacea7.png)

The notifications are sent to SNS using [RQ](https://github.com/nvie/rq) to asynchronously `POST` to [DispatchR](https://github.com/Hearst-Hatchery/dispatchr).

![Bark sequence diagram](https://cloud.githubusercontent.com/assets/4787/22449770/2a9a9de8-e730-11e6-8a4e-31794cb867a3.png)