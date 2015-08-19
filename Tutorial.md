Welcome to the Node Mapper user step by step guide. This tutorial will help you create your first Node Mapper graph visualization.

###Step 0: Understanding what are Nodes, Edges, Entities, ID, Names and Type of Entity in Node Mapper

A network graph is composed of two basic items: **Nodes** and **Edges**. In layman's terms Nodes are **Balloons** and Edges are the **Arrows** that connect the Balloons to each other.

In the [Spreadsheet template](https://docs.google.com/spreadsheets/d/1ozfvHPGlDLIE2idxnj2iDg2H_ZLJYxtgwSgjCKGfnUw/pubhtml) you will see in Step 1 you will find weird concepts like Nodes, Edges, Entities, ID, Names and Type of Entity. Before you open it, read this: 
* Nodes have a unique identifier or ID: 1, 2, 3 or A, B, C... 
* Nodes are [Entities](https://en.wikipedia.org/wiki/Entity). 
* A Entity can be a person, place, company, institution, place, animal, object, etc. 
* Each Entity has a name. 
* Edges are the links that connect two or more Nodes. 

Here is how a Node with its Name and Type looks like in the Data table you will open in the Spreadsheet template in Step 2:

Node ID      | Name of Entity (or name of Node) | Type of Entity (or type of Node)
------------ | -------------                    | -------------
1            | Maria                            | Person

* Because Node Mapper wants to be flexible, the description of a **Type of Entity** can be very strict (choose to only use descriptions like: person, company, institution or place) or very flexible open and creative (choose other descriptions like: offshore company, proxy, drug lord, unicorn, Scientology ring leader, dark money donor, cat lover, policy wonk, sports writer, etc). 

Node ID      | Name of Entity (or name of Node) | Type of Entity (or type of Node)
------------ | -------------                    | -------------
2            | Peter                            | Beer Brewer



*For a much more detailed and scientific explanation about what are Nodes and Edges, see Wikipedia articles [Graph Theory](https://en.wikipedia.org/wiki/Graph_theory) and [Network Theory](https://en.wikipedia.org/wiki/Network_theory). Go here for [what`s an Entity?](https://en.wikipedia.org/wiki/Entity)
##Step 1: Add data to the Spreadsheet template
* Open the [Spreadsheet template](https://docs.google.com/spreadsheets/d/1ozfvHPGlDLIE2idxnj2iDg2H_ZLJYxtgwSgjCKGfnUw/pubhtml). 
* Understand how to organize the data in the Spreadsheet template: 
The template has 3 pages.
1. Data: Each entity must have an ID Column 1 add and ID (1, 2, 3 or A, B, C). Column , add the Name of the entity (person, place, organization, animal, etc.) and in the third column you add the type of entity (can be a very strict description, such as: person, company, institution... or very flexible description: offshore company, proxy, drug lord, unicorn, Scientology ring leader, etc). 
![Page where you add id, name of the entity and the type of entity](https://www.dropbox.com/s/tuty0thjzlflzb5/Captura%20de%20pantalla%202015-08-19%2015.38.02.png?dl=0) 
1. Connections
![Page where you connect two entities and detail how they are connected](https://www.dropbox.com/s/mtcuzz7nk36400h/Captura%20de%20pantalla%202015-08-19%2015.38.13.png?dl=0)
1. Nodes
![Page where you add each Nodes id](https://www.dropbox.com/s/0togcsmboxck8vx/Captura%20de%20pantalla%202015-08-19%2015.38.25.png?dl=0)


the example of the template. This template has 3 pages: 
- Data 
- Connections 
- Nodes 
- Data page: 
In this [example template](https://docs.google.com/spreadsheets/d/1ozfvHPGlDLIE2idxnj2iDg2H_ZLJYxtgwSgjCKGfnUw/pubhtml) we just use Names of People and Organizations and Person, Company and Institution for the types of entities as you can see here: 
2. Nodes: PENDING
3. Connections: PENDING


* Publish the spreadsheet to the web
* Copy the url of published spreadsheet
* Pase the url it in the url field of PENDING
* Click on load data, choose settings, preview and save the network visualization
* Copy the url of the network visualization to share it with others or 
* Copy the embed code and paste it in your website