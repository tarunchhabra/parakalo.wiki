
https://blog.bitsrc.io/state-of-micro-frontends-9c0c604ed13a

# The State of Micro Frontends

One of the more controversial topics in frontend web dev is microfrontends. Are they worth it? Should you really split up your application? Do you really need to use this now?







One of the more controversial topics in frontend web dev is microfrontends. Are they worth it? Should you really split up your application? Do you really need to use this now? Is this just another thing for consultants to earn money?
While there are many myths, we cannot deny that they are becoming more popular each day. Let’s see who’s using them, why they are used at all, and what solutions exist to get started easily.
Tip: Learn how we build micro-frontends at Bit 🚀
How We Build Micro Frontends
Building micro-frontends to speed up and scale our web development process.
blog.bitsrc.io

What are Microfrontends Anyway
Microfrontends try to bring some of the benefits acquired by splitting up larger backend systems into microservices to the frontend.
The major problem here is that parts are always consumed or experienced as a whole.
While a backend system is never consumed as a single thing, the frontend is directly responsible for the user experience (UX).
There are multiple ways to tackle this problem. The most simplistic way would be to replace the data transfer model of the existing APIs with an HTML output. Going from one service (view) to another would be just a hyperlink. The downside is that this approach, while valid will certainly not bring the desired UX for most use cases.

Evolution of Distributed Web Apps
Obviously, more sophisticated ways of bringing smaller pieces of UI, which have been independently developed, together in one consistent frontend are required. This can be regarded as the next step in the evolution of distributed web apps.
A good question is the relation from microfrontends to components and modules. It turns out, that all these concepts try to bring some reusability and responsibility in form of a unit of work. The only difference is the kind of level, which is addressed.
Components are building blocks of the underlying UI library
Modules are building blocks of the corresponding runtime
Packages are building blocks of the dependency resolver
Microfrontends are building blocks of the presented application
Microfrontends thus represent the organs in the body, while packages resolve to their cells, modules to molecules, and components correspond to atoms.
Why are Microfrontends Used
There are multiple reasons for using microfrontends. Quite often the main reason is technical in nature, however, ideally there are real business cases (or cases for enhanced UX) behind using microfrontends.
At its core a microfrontend solutions seek for the following properties:
individual pieces of the frontend can be developed, tested, and deployed independently
individual pieces of the frontend can be added, removed, or replaced without rebuilds
the different pieces of the frontend may be created using different technologies
Consequently, microfrontends are all about decoupling. They start to make sense when the application reaches a certain size. One of the benefits is that many more potential team splits are possible, incl. the creation of smaller full stack teams.

Allowing Full-Stack Teams
Microfrontends can be very relevant when one or more of the following bullet points are given:
Multiple teams contribute to the frontend
Individual parts should be activated, deactivated, or rolled out on specific users or groups
External developers should be able to extend the UI
The feature set of the UI is growing on a daily or weekly basis — without impacting the rest of the system
Development speed should be a constant despite a growing application
Different teams should be able to use their own tooling
Who’s Using Microfrontends
More and more companies are actively using microfrontends. A recent list includes organizations such as
DAZN
Elsevier
entando
Fiverr
Hello Fresh
IKEA
Bit.dev
Microsoft
Open Table
OpenMRS
Otto
SAP
Sixt
Skyscanner
smapiot
Spotify
Starbucks
Thalia
Zalando
ZEISS
… and many more!
The approaches taken by these companies are certainly different, however, their intentions are mostly the same.

Companies using Microfrontends by Luca Mezzalira
The list is growing every day. From consulting companies such as ThoughtWorks or HLC to SaaS providers such as SalesPad or Apptio. But also more classical companies are betting on it. One example here is German hidden champion Hoffmann Group.
The example of the Hoffmann Group is a great case to show that microfrontends do not require large teams, nor do they require in-house resources. They have chosen microfrontends in particular due to their interactions with multiple service providers.
Example of Micro frontends with components
The Bit.dev platform, and its marketing website, are both built with React components which are managed with… Bit.
Take a look at the page. You can hover over different components on the page to see what’s their “origin collection”. Click on the component name (on top) to inspect the component and even install it in your project.

This page is built from components developed in two different codebases on GitHub, “base-ui” (see collection on Bit ) and “evangelist” (see collection on Bit)


The base-ui collection serves as a design system (also published using Bit). Components in the evangelist collection (used for marketing pages) use some of the components available in base-ui to maintain a uniform look-and-feel through the different MFs.
In that example, Bit is used both as a way to deliver features autonomously and as a way to keep a consistent UI across different Micro Frontends.
How to Build Microfrontends
This is an interesting question with, unfortunately, a foggy answer: Like for microservices there is no single approach that works for everyone or is established as an industry standard.
Unlike microservices, microfrontends do not only differ in implementation details, but already in very elementary things. As a result, we need to distinguish between the main area of use. While some server-side frameworks also allow client-side composition, the same is true in the other direction.
Client-Side Frameworks
The largest variation of frameworks exists for client-side microfrontends. Some of these also allow server-side rendering.

Client-Side Composition
The following frameworks implement this (or a similar) pattern:
Piral
Open Components
qiankun
Luigi
Frint.js
Server-Side Frameworks
On the server-side a variation of frameworks exists. Some of them are just libraries or frameworks for express, while others already come in form of services that need to be rolled out in your infrastructure.

Server-Side Composition
The following frameworks implement this (or a similar) pattern:
Mosaic
PuzzleJs
Podium
Micromono
Helper Libraries
There are also some helper libraries that either provide some infrastructure for sharing dependencies, routing events, or just bringing together different microfrontends and their lifecycles.
One example is the handling of shared dependencies via mechanisms such as import maps or bundler specific chunks.

Sharing Dependencies using Import Maps
The following libraries help to reduce boilerplate code:
Module Federation
Siteless
Single SPA
Postal.js
EventBus
Take the Survey
I’d love to have another take on this using some community data. But I need your help to get this data.
I’ve prepared a simple survey using Google Forms. It should take less than 5 minutes to fill it out. Please spread the link via the channels of your choice (e.g., Twitter). Much appreciated!
I’ll let the survey run until end of August. The result will be published in the beginning of September.
What’s Next for Microfrontends
While some people see things converging with helper libraries such as module federation, most will attach on to their solutions. The good news is that many frameworks make it easy to write code that does not result in a huge vendor lock in. Nevertheless, what’s missing is a common standard that makes it easy to exchange solutions at least on a technical basis.
Another thing that is currently missing is acceptance and broader adoption in the community.
While the pattern of microfrontends gains popularity, a large fraction of the community is still in doubt.
One of the reasons is that microservices have not been regarded as another tool for specific scenarios, but as a kind of best practice and standard to follow when designing backends. This is obviously not as it should be and consequently microfrontends should not be regarded as a silver bullet either.
Conclusion
The available amount of existing solutions and their uses in many projects around the world send a strong signal: Microfrontends are ready to be used! I would recommend checking a variety of patterns and solutions before actually starting a larger/production-grade project.
I hope you enjoyed this article! I would love to hear in which camp you are — and why. Do you love, tolerate, or despise them?
Learn More
How We Build Micro Frontends
Building micro-frontends to speed up and scale our web development process.
blog.bitsrc.io

Building a React Component Library — The Right Way
Create an ultra-modular component library: Scalable, Maintainable, and with a Blazing-fast setup.
blog.bitsrc.io

4 Practical Ways to Build Micro Frontends
Scale and speed modern web architecture through micro frontends in useful ways.
codeburst.io

Distributed Web Development Teams: Productivity Through Autonomy
Getting the most out of a distributed workforce with independent components and Bit.dev.
blog.bitsrc.io

Bits and Pieces
Bit is the #1 Micro Frontends Platform -> Try it at bit.dev


Follow
1.4K


6


Software Development
Front End Development
JavaScript
Micro Frontends
React
1.4K


6







Florian Rappl
WRITTEN BY

Florian Rappl
Follow
Technology enthusiast and solution architect. Currently busy with microfrontends.

Bits and Pieces
Bits and Pieces

Follow
The best of web and frontend development articles, tutorials, and news. Love JS? Follow to get the best stories.

More From Medium
More from Bits and Pieces
Common NPM Mistakes Every Developer Should Avoid
Bhagya Vithana in Bits and Pieces
Aug 30 · 5 min read
617


More from Bits and Pieces
Threats of Using Regular Expressions in JavaScript
Dulanka Karunasena in Bits and Pieces
Sep 2 · 5 min read
600


More from Bits and Pieces
Passwordless Authentication for Better Security
Pavindu Lakshan in Bits and Pieces
Sep 7 · 6 min read
226


Learn more.
Medium is an open platform where 170 million readers come to find insightful and dynamic thinking. Here, expert and undiscovered voices alike dive into the heart of any topic and bring new ideas to the surface. Learn more

Make Medium yours.
Follow the writers, publications, and topics that matter to you, and you’ll see them on your homepage and in your inbox. Explore

Write a story on Medium.
If you have a story to tell, knowledge to share, or a perspective to offer — welcome home. It’s easy and free to post your thinking on any topic. Start a blog

About

Write

Help

Legal