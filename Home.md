<img alt="Speedrun" src="https://speedrun.nobackspacecrew.com/images/speedrun.png" align="right">

# What is it?

Documentation can tell you how to do something, but can't do it for you. Speedrun can.  Speedrun is a power up for GitHub markdown that infuses documentation with the ability to [[prompt for inputs|Prompts]], [[run JavaScript code|Using-Javascript]], reference [[centralized configuration|Speedrun-Configuration]] and seamlessly [[get credentials|Getting-AWS-Credentials]] for authorized users.  Now your documentation is a tool with the context necessary to do what you want with a simple click.

# Why?

When you document how to do something, you are only getting someone half-way there.  Someone can find your steps and follow them, but they are still responsible for setting up their environment, getting credentials, and replacing inputs.  Any mistakes and they have lost time.  You can create a tool that makes it easier, but you need to deploy it, patch libraries and manage hosting infrastructure.  Speedrun gets your users the whole way there by enabling you to build documentation and tools at the same time with instant, serverless hosting.

# When?

```mermaid
flowchart TD
    A[Build a tool] --> B{Do you want to do it fast?}
    B -- Yes --> C
    C[Use Speedrun]
    D[Use something else]
    B -- No --> D
```

# Use Cases
1. Creating documentation that can do it for you
1. Creating executable runbooks
1. Dynamically deeplinking into the AWS console or any website
1. Wrapping a command line with a UI
1. Reducing toil, clicks, and user error
1. Enabling a non-technical user to click a button to do something
1. Encouraging [least privilege access](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege) by reducing effort to use scoped-down roles
1. Encouraging a "Fix It" culture, it's easier to do it than put it in the backlog
1. Embedding iframes in your documentation
1. Auditing who did what, every AWS interaction is associated with a user and can be traced in [CloudTrail](https://aws.amazon.com/cloudtrail/)

# Getting Started
Follow the [[Getting Started|Getting-Started]] guide
