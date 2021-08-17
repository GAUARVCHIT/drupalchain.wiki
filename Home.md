__DrupalChain__ module connects Drupal Webform to Multichain Blockchain. This module facilitates asset transfer, publishes items to Multichain data streams. These module’s functionalities are achieved through custom webform handlers, plugins and controllers. Custom Webform handlers extends Drupal Webform backend functionality like sending email, sending data to remote database, etc. Here, Webform handler is handling asset transfer and data streams in the backend. In the backend, these handlers receive webform’s submitted data, organizes it and makes JSON-RPC request to Multichain server. It displays transection id, if transection has gone through. 

#### Installation ####
* Drupal 8.x
* cURL PHP extension
* [Multichain](https://github.com/GAUARVCHIT/drupalchain/wiki/Multichain-Setup)
* [drupalchain](https://github.com/GAUARVCHIT/drupalchain/wiki/DrupalChain-Module-Setup) custom module
* [Webform Module](https://www.drupal.org/project/webform)

#### Current Features ####
* Displays detailed information about Multichain blockchain on Drupal Web Page
* Sending and Receiving assets to different account from Drupal
* Disease stream: Webform to create stream for every disease on chain
* Patient Info stream: Publishing Patient information to individual Disease stream on chain