# Welcome to the MultiDasher wiki!

## Instalation of MultiDasher on a virtual machine

As enabling a MultiDasher instance to connect out through personal firewalls and ensuring IP routing is conducted correctly requires some networking knowledge, we recommend you start with a virtual machine.

Amazon Web Services provides free cloud servers for personal use. The easiest way to get started is probably to go to the [AWS Setup Instructions](https://github.com/Chainfrog-dev/multidasher/wiki/AWS-Setup-Instructions).

Other cloud service providers exist, for example DigitalOcean and Microsoft Azure.

If you want to use MultiDasher on your own machine, we recommend a virtual box, for example using Vagrant. See the [Vagrant Setup Instructions](https://github.com/Chainfrog-dev/multidasher/wiki/Vagrant-Setup-Instructions) for a step by step guide.

## Initial proposal (MVP) feature set:

1. Joining chains
2. Creating chains
3. Viewing and granting permissions
4. Asset management
    1. Create assets
    2. List assets
    3. Transfer assets
5. Chain visualizer
    1. Block viewer
    2. Drill down into blocks

Subsequent extensions (we are looking for feedback on the importance and other suggested features here!)

1. List streams
2. Create streams
3. Publish Drupal data through streams
    1. User database
    2. Images
    3. Static text content
    4. Blog posts and comments
4. GDPR issues
5. Security issues
    1. Address/key dumps
    2. Passphrase locked wallets
    3. In-memory wallets
    4. Cold-storage
6. Multiple users for same node
7. Separate Drupal modules for MultiDasher functionality

## TODO: Feature Voting

It is our intention to launch MultiDasher with a connection to a blockchain called Frogchain, which
will have voting tokens. Each feature should have its own Wiki page, with an address. Sending voting
tokens to a feature address allows participants to register their interest in future feature
development (and uses a blockchain!).

