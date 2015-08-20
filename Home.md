 

1. [What is Node Mapper?](#what-is-node-mapper)
2. [What problem does it solve?](#what-problem-does-it-solve)
3. [Who is this for?](#who-is-this-for)

2. [What is it for and what it is not for?](#what-is-it-for-and-what-it-is-not-for)
3. [How can you use it?](#how-can-you-use-it)
4. [How to run NodeMapper](#how-to-run-nodemapper)
5. [How to contribute](#how-to-contribute)
6. [Credits](#Credits)

What is Node Mapper? 
-----------
**Node Mapper** is a easy to use tool that allows you to add data in a Google Spreadsheet template and build simple visualizations of networks without coding, to publish or embed them in your website.

What problem does it solve?
-----------
Building network graph visualizations for storytelling requires skillful developers, designers and resources that not all newsrooms and civic organizations have access to. 
 
This is something that we learned at [Poderopedia.org](www.poderopedia.org) - a data journalism platform and community that maps who is who in business and politics to show conflicts of interest -, from speaking and working with journalists and activists from small and medium organizations in Latin America, the U.S., Europe, Africa and Asia, which are driven by pressing questions, willing to do the work to find the answers and tell their discoveries to their communities in pursue of change. 

Usually their stories look at who is connected to whom and in which way in order to understand hidden relations that can unlock newsworthy meanings of apparently unrelated events. Visualizing that, is powerful. It helps the story. And **it should be easier, faster and less complicated** for people who don`t know how to code.

However, when we show the vast set of existing [tools for network graph visualization](https://docs.google.com/spreadsheets/u/1/d/1Xo-ehJatzmxMek6gPG0h-d7yRSuiO6_flViTQNMAku0/edit?usp=sharing) to reporters and civic advocates, the look on their faces reflects their sense of urgency and lack of digital literacy. 

That is why we built Node Mapper. So you can go from a spreadsheet to a network graph visualization in less than 15 minutes. 



The **goal** of Node Mapper is to expand and democratize the use of data to do visual storytelling, by allowing people and organizations that don`t have access to programmers, to create and and publish network graph visualizations in a fast and simple way. 
we can democratize and lower the access level to tools for journalists and citizens who dont know how to code but want to publish network graphs with stories to tell.

Who is this for? 
-----------
* Journalist and citizens that have questions, find the answers and publish stories with their findings.
* Journalist who do written pieces that have to do with connections (conflicts of interest, corruption, family ties, technology trends, funding for startups, etc.) that don`t have coding skills or access to work with a programmer.
* Citizens who are active on civic media and care about their communities so they report on the issues that affect them and publish stories or launch campaigns about those issues (a energy company that is messing up with the environment, a major that is working too close with a lobbyist and it`s letting a real state contractor build a building that impacts on the neighborhood, etc.)

###What do users need/want to do?
* Visualize and share their findings about a topic with their communities in a easy fast way. 
* Build and publish visualizations of network graphs without the aid of a programmer and do it on deadline.
* Use visualizations of network graphs as the center piece of a story and include other contents about the network.
* Use visualizations of networks of connections as a secondary piece in a story to provide visual context and understanding of what they are writing about
* Have a step by step guide that helps them build and publish a visualization of network graphs. Hopefully with examples templates where they can replace the example information. Maybe some customization but they are ok with something simple with 1 or 2 options.
* Visualize networks with less than 100 nodes, being 20 to 30 nodes the average. 
* Don`t want to use the tool for forensic analysis
* Users are not interested in displaying Big Data. No hairballs.

###Did you do any research for this?
Yes. A lot. In the research stage for Node Mapper we reviewed many awesome tools and interviewed more than 50 people from newsrooms, Academia and civic organizations. We also checked which are the charting and timeline tools most used by journalist in small and medium newsrooms with tight budgets, to find a pattern: The most used tools include a template, a step by step guide and some basic customization options. 


What problem does Node Mapper solve?
-----------
Building Network Graph visualizations for storytelling should be easier, faster and less complicated for people who don`t know how to code and don`t have access to work with a developer. 

What is it for and what it is not for
-----------

This tool has some end user assumptions:
* You know what you want to show as a network visualization.
* You want to publish a network visualization, not analyze it.
* You have a story to tell and including a network visualization can give your story more depth and visual context.
* It`s designed for small network graphs (20 to 30 nodes average, around 100 nodes max. for clarity), not for big hairballs
* It should help people show and tell relevant relations giving nodes and edges (entities and connections) weight and as much context as possible. Not give 2 very different relations the same weight. For example: conspiracy theorist believe that if you are member of the board of X, then you are part of a global secret ruling group lead by Y. Providing good examples and guidelines can help with user behaviour.
* It should help people become “network visualization” savvy to learn the basic concepts to grow from then to more complex projects.

How can you use it?
---------------

With NodeMapper you 
* Open the [spreadsheet template](https://docs.google.com/spreadsheets/d/1ozfvHPGlDLIE2idxnj2iDg2H_ZLJYxtgwSgjCKGfnUw/pubhtml) 
* Add data into the spreadsheet template 
* Publish the spreadsheet to the web
* Copy the url of the published spreadsheet
* Paste the url in the url field of the [Node Mapper page](http://ec2-52-1-75-20.compute-1.amazonaws.com/#/)
* Click on load data and choose network settings
* Visualize network and save it
* Copy the url of the network visualization and share it with others or 
* Copy the embed code and paste it in your website


How to run Node Mapper
--------------------

Build Process

1. Run `npm install` to install development dependencies

2. Run `gulp` (if you have gulp installed globally) else run `./node_modules/.bin/gulp`
 
How to contribute
--------------------

Want to help us make NodeMapper awesome? Great! Please open and [issue](https://github.com/poderomedia/node-mapper/issues) for code, feature ideas, bugs, etc. 

Credits
--------------------

[Kevin Hu](http://kevinzenghu.com), [Manuel Aristarán](http://jazzido.com), [Miguel Paz](http://twitter.com/miguelpaz).

Poderomedia would like to give a special thank you to Kevin and Manuel for contributing their time and enthusiasm to develop the first proof of concept of NodeMapper. 
Acknowledgments go as well for their help and feedback to César Hidalgo (director of the MacroConnections Group at MIT MediaLab), Ethan Zuckerman (director of the Civic Media Group at MIT MediaLab), the 2015 Nieman fellows and the Berkman Center for Internet and Society fellows of 2015.