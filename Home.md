# Welcome to the MultiDasher Wiki!

MultiDasher is a Drupal system (currently with an Angular front-end) that connects to a MultiChain backend. It allows you to deploy and manage blockchains using a graphical interface.

See [Status](https://github.com/Chainfrog-dev/multidasher/wiki/Status) for the current state of the software.

## Installation of MultiDasher on a virtual machine

Enabling a MultiDasher instance to connect out through personal firewalls and ensuring IP routing is conducted correctly requires some networking knowledge, so we recommend you start with a virtual machine.

Amazon Web Services provides free cloud servers for personal use. See the Wiki for [AWS Setup Instructions]( https://github.com/Chainfrog-dev/multidasher/wiki/AWS-Setup-Instructions). Other cloud service providers exist, for example [DigitalOcean](https://www.digitalocean.com/), [Google Cloud Platform](https://cloud.google.com/compute/docs/quickstart-linux) and [Microsoft Azure](https://azure.microsoft.com/en-us/free/).

If you want to use MultiDasher on your own machine, we recommend a virtual box, for example using Vagrant. See the [Vagrant Setup Instructions](https://github.com/Chainfrog-dev/multidasher/wiki/Vagrant-Setup-Instructions) for a step-by-step guide.

To enable secure HTTPS connectivity (strongly recommended) you will need to set up an A Host for a domain or subdomain to point at your server instance, as HTTPS requires digital certificates that are linked to domain names. See [Domain Names and Digital Certificates](https://github.com/Chainfrog-dev/multidasher/wiki/Domain-Names-and-Digital-Certificates).

## Starting to Contribute

As Drupal comes with a lot of scaffolding, the [Where Is The Code](https://github.com/Chainfrog-dev/multidasher/wiki/Where-Is-The-Code%3F) page can help you get started by explaining where the actually nuts-and-bolts of the system are.

## Initial proposal (MVP) feature set:

MultiDasher is a blockchain project, so it makes sense to us to use digital assets to track all sorts of things. When you sign up you should receive some "votes" assets that you can send to feature addresses, in order to vote for the next feature that should be added. Each feature has its own page (starting with FP:), and an address at the bottom that you can send votes to.

The project maintainers will regularly inspect the vote tally, and make further development decisions based on this. We can't guarantee that a feature with the most votes will be developed first, but we'll give it significant weight during deliberations.

## Feature List

* [Automating joining chains](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Automating-Joining-Chains)
* [Creating chains](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Creating-Chains)
* [Viewing and granting chain permissions](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Viewing-and-Granting-Chain-Permissions)
* [Asset management](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Asset-Management)
* [Chain visualizer](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Chain-Visualizer)
* [Managing data streams](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Managing-Data-Streams)
* [Publish Drupal data through streams](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Publish-Drupal-Data-Through-Streams)
* [GDPR issues](https://github.com/Chainfrog-dev/multidasher/wiki/FP:GDPR-Issues)
* [Security issues](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Security-Issues)
* [Multiple users for same node](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Multiple-Users-For-Same-Node)
* [Separate Drupal modules for MultiDasher functionality](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Separate-Drupal-modules-for-MultiDasher-functionality)
* [Documentation](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Documentation)
* [Test automation](https://github.com/Chainfrog-dev/multidasher/wiki/FP:Test-Automation)

