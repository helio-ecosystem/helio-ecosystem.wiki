
This short tutorial aims at helping deploying a pre-configured Helio Publisher to showcase its basic features. This service provides configuration for publishing RDF from a `turtle` file located in a link and a SPARQL endpoint to query the published data.

#### 1. Download the service

Access and download the [quick start release](https://github.com/helio-ecosystem/helio-publisher/releases/tag/quickstart_4.0.0). Unzip the file and the output folder must contain these files:
* **db**: contains the publisher database where all the configurations are stored, no other data is kept or stored by the publisher only configurations of the service.
* **README.md**: contains some indications on how to run the service.
* **views**: is the folder that contains the HTML views used by the Publisher service.
* **helio-publisher-X.X.X.jar**: the executable to run the  Publisher service.
#### 2. Run the service
In order to run the service open a **terminal** and run the following command:

``
java  -jar helio-publisher-4.0.0.jar
``

The Publisher service will start on ports `4567` and `9000`. Accessing `http://localhost:9000/resources` through a browser provides a view of the triplets been published (note that depending on remote link it can take a bit to load). The same endpoint can be access programmatically and provides raw `Turtle` data. Accessing `http://localhost:9000/sparql` provides a SPARQL query endpoint view, instead `http://localhost:9000/api/sparql` provides the programmatic access to the endpoint SPARQL.  

If the endpoint `http://localhost:9000/resources` is accessed the following capture shows the view it displays. Note that the data is been accessed on the fly from `https://dbpedia.org/data/Parque_del_Buen_Retiro,_Madrid.ttl` so it can take a bit. 
![img0](https://github.com/helio-ecosystem/helio-ecosystem/assets/4105186/47e16105-3b9f-444c-961d-c2638221c0a7)


If the endpoint `http://localhost:9000/sparql` is accessed this is the view it displays:
![img1](https://github.com/helio-ecosystem/helio-ecosystem/assets/4105186/3f324b6d-6d84-46c7-858a-16c4aae6fd0e)


#### 3. Setup the service

Open a browser and type `localhost:4567` then the following window will be displayed. Choose in the left menu the option Endpoints.

![main menu](https://github.com/helio-ecosystem/helio-ecosystem/assets/4105186/38ad1cc9-3b88-4fcd-93e0-2e8db235e9ce)
![highlight_main_menu](https://github.com/helio-ecosystem/helio-ecosystem/assets/4105186/1aad5b6c-24af-4865-b200-ca32ec448eba)

After choosing endpoints the following menu will be displayed.

![shot3](https://github.com/helio-ecosystem/helio-ecosystem/assets/4105186/f564ff0e-2969-4e0d-b574-8960215b83c7)


Click on the edit button (orange) to modify the source of data called `Link to RDF data`. Do not modify the other endpoint.

![shot4](https://github.com/helio-ecosystem/helio-ecosystem/assets/4105186/8f86c6a4-5a20-4fa7-94ee-093bbf07b641)

The link highlighted in the following capture must be replaced by another chosen by the user. Then click on `Save` button.

![shot5](https://github.com/helio-ecosystem/helio-ecosystem/assets/4105186/b79ce169-371f-4291-85ca-fafa3bca66ed)

Finally to test that everything works fine, access the endpoint `http://localhost:9000/resources` and check that the data from the provided link is been published

