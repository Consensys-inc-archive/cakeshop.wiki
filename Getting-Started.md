##Getting Cakeshop

* [Download](https://github.com/jpmorganchase/cakeshop/releases) the latest WAR file
* Save WAR file in a folder of your choice
* Optionally rename WAR file to cakeshop.war

## Running Cakeshop:

###Requirements
* Java 7+

There are a few ways in which you can run Cakeshop (see the sections below for details on each):

1. **Default mode**: <em>Used when you want Cakeshop to start up an Ethereum node.</em> Running Cakeshop in the Default mode will start up Cakeshop and also start running a regular geth node (on a private/test network).
2. **'Attach' mode**: <em>Used when you want to attach Cakeshop to an already running Ethereum-like node.</em> Running Cakeshop in 'Attach' mode will initialize Cakeshop but not start it nor start any Ethereum node.  Once Cakeshop initialization is complete you can configure it to use the RPC details of your running node . When you then start Cakeshop it will attach to your node.
3. **Multi-Instance Set Up**: <em> Used when you want to run Cakeshop on more than one node in your network</em>. Cakeshop is currently designed to work directly with a single Ethereum-like node, however you can set up multiple instances of Cakeshop (each which could either have been started in 'Default' mode or 'Attach' mode) such that each can talk to a different node. 

NOTE: you can use the Attach mode or Multi-Instance setup configuration to run Cakeshop on [Quorum](https://github.com/jpmorganchase/quorum) nodes.  See below for connecting Cakeshop to the [7nodes](https://github.com/jpmorganchase/quorum-examples/tree/master/examples/7nodes) network from the quorum-examples repo.

#### The below commands assumes you have renamed the WAR file to cakeshop.war

###Default Mode
1. In a terminal window run:

    ```
    $ cd path/to/cakeshop/war  
    $ java -jar cakeshop.war 
    ```

2. Open **http://localhost:8080/cakeshop/** in your browser (Firefox/Chrome supported)

###Attach Mode
1. In a terminal window run:

    ```
    $ cd path/to/cakeshop/war
    # The 'example' arg will unpack the war file and set up the cakeshop data folders but will not actually start a node
    $ java -jar cakeshop.war example 
    ```
2. Navigate to path/to/cakeshop/war/data/local
3. Make the following edits to the application.properties file:
  * set `geth.url` to the `rpcport` of your ethereum node, i.e. if your geth `rpcport` is 22001 then `geth.url=http\://localhost\:22001`
  * ensure `geth.auto.start` is set to `false`
  * ensure `geth.auto.stop` is set to `false`
4. Run:

    ```
    $ java -jar cakeshop.war 
    ```
5. Open **http://localhost:8080/cakeshop/** in your browser (Firefox/Chrome supported)

###Multi-Instance Setup

Although Cakeshop currently has a one-to-one mapping with the underlying Ethereum-like node that it connects to, it is possible to have multiple Cakeshop instances running on the same machine, each connecting to a different Ethereum-like node. The best way to achieve this is to create separate Cakeshop folders for each node and then attach to each separately.

1. In terminal window 1 run:

    ```
    cd path/to/cakeshop/node1/
    $ java -jar cakeshop.war example
    ```
2. Navigate to path/to/cakeshop/node1/war and edit **application.properties** per the instructions for [['Attach' Mode|Getting Started#attach-mode]] as described above 

3. In terminal window 2 run:
    ```
    cd path/to/cakeshop/node2/war
    $ java -jar cakeshop.war example
    ```
4. Navigate to path/to/cakeshop/node2/war and edit **application.properties** per the instructions for [['Attach' Mode|Getting Started#attach-mode]] as described above 
5. In terminal window 1 run:

    ```
    cd path/to/cakeshop/node1/war
    $ java -jar cakeshop.war 
    ```
6. In terminal window 2 run:

    ```
    cd path/to/cakeshop/node2/war
    $ java -Dserver.port=8081 -jar cakeshop.war # Cakeshop will now be available on localhost:8081
    ```
7. In browser window 1 open http://localhost:**8080**/cakeshop/
8. In browser window 2 open http://localhost:**8081**/cakeshop/

### Running Cakeshop on quorum-examples
You can use the 'Attach' mode to use Cakeshop to explore the quorum-examples [7nodes](https://github.com/jpmorganchase/quorum-examples/tree/master/examples/7nodes) network.

To do so:

1. Follow the instructions in the [7nodes](https://github.com/jpmorganchase/quorum-examples/tree/master/examples/7nodes) example to start the 7nodes network (running vagrant up, init.sh, start.sh etc.)
2. Follow the instructions listed under the 'Attach' mode as described above, using the `rpcport` of the node you want to explore as found in the 7nodes [start.sh](https://github.com/jpmorganchase/quorum-examples/blob/master/examples/7nodes/start.sh) file.