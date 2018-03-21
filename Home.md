# AutomationBricks documentation

AutomationBricks is a set of CloudForms automation primitives, created at a time to match specific specific projects needs. To be easily redeployed they have been redesigned and documented so to be as generic as possible .
This wiki contains documentation for existing bricks and will be extended as new bricks will be added.

Targeted audience is supposed having a first level of experience about CloudForms and ManageIQ.
The core knowledges such as creating services, tags, provisioning or retiring, etc... will not be explained in detail so far as it would exceed this wiki objectives.

There are some excellent resources available, including the standard [Red Hat CloudForms Documentation](https://access.redhat.com/documentation/en-us/red_hat_cloudforms/)  and, obviously, what I consider as a ultimate reference on the subject, [Peter McGowan's free books](https://github.com/pemcg) such as Mastering Automation in Cloudforms and ManageIQ series. (note that some of those are published by O'Reilly, so are available as regular books)

Each Brick will present which knowledges are supposed known and mastered as a pre-requisite to their use. Hints about where to find more informations on topics will be given.

## Documentation content

* **[CustomStateMachines](https://github.com/bjgillet/CloudForms-Automation-Bricks/wiki/CustomStateMachines)** : A way to dynamically select VM provisioning/retirement StateMachines. Covers both Infrastructure and Cloud VMs. Preserves the default behavior if no explicit custom setup is done on VM catalog items, so is totally transparent to standard logics.

## About this documentation :
Each brick should contain a short introduction and 3 sections :

* Use cases / detailed presentation
* Quick start guide
* Implementation

## About the code :

* For re-usability purpose, any code should be documented when appropriate.
* Each class/function/method has a header. 
* Main code is identified.
* Hard coding of values is avoided whenever possible.
* Logs should be verbose on debug.
* Each method contains a beginning @debug boolean for activating debug logs.