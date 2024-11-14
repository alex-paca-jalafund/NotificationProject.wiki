# C4 Architecture model

```plaintext
workspace {

    model {
        user = person "User" "External users or systems triggering events for notifications"
        
        notification_system = softwareSystem "Asynchronous Event-Driven Notification System" "Processes events and dispatches notifications through multiple channels asynchronously." {
            message_queue = container "Event Emiter." "Queue of messages"
            event_listener = container "Event Listener" "Service" "Listens to incoming events from the queue for asynchronous processing."
            event_processor = container "Event Processor" "Service" "Processes events and routes them to appropriate channels based on predefined rules." {
                event_filter = component "Event Filter" "Filters events based on rules before routing."
                event_router = component "Event Router" "Routes events to appropriate channels."
                
                event_filter -> event_router "Routes valid events based on filtering"
            }
            notification_dispatcher = container "Notification Dispatcher" "Service" "Asynchronously dispatches notifications to channels." {
                email_sender = component "Email Sender" "Sends email notifications."
                sms_sender = component "SMS Sender" "Sends SMS notifications."
                push_notification_sender = component "Push Notification Sender" "Sends push notifications."

                email_sender -> sms_sender "Logs SMS notification dispatch"
                sms_sender -> push_notification_sender "Logs push notification dispatch"
            }
            retry_handler = container "Retry Mechanism" "Service" "Handles failed notifications by retrying asynchronously."
        }

        user -> message_queue "Sends events to"
        message_queue -> event_listener "Queues events for"
        event_listener -> event_processor "Processes event data asynchronously"
        event_processor -> notification_dispatcher "Routes to notification channels"
        notification_dispatcher -> retry_handler "Retries failed notifications"

    }

    views {
        systemContext notification_system {
            include *
            autolayout lr
        }

        container notification_system {
            include *
            autolayout lr
        }

        component event_processor {
            include *
            autolayout lr
        }
        component notification_dispatcher {
            include *
            autolayout lr
        }
        
        theme default
    }
}
```
***

## How can i see it?

1. Copy the code located above.
2. Paste on: [Structurize-c4-model](https://structurizr.com/dsl)
3. Click on button "Render"