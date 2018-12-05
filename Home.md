Welcome to my learning steps!

A place to post links to examples of and disussions about web and app.

## Entries from 2018

### Build systems

Found on this [reddit thread on bazel](https://www.reddit.com/r/programming/comments/94yoe1/bazel_is_the_worst_build_system_except_for_all/)

 * this [comment on bazel and the tool infrastructure at google and the reply](https://www.reddit.com/r/programming/comments/94yoe1/bazel_is_the_worst_build_system_except_for_all/e3ovj2w/)
 * An explanation why the [build system has to handle the delta detection and parallelization](http://gittup.org/tup/build_system_rules_and_algorithms.pdf).
 * A writeup on [build-systems](https://www.microsoft.com/en-us/research/uploads/prod/2018/03/build-systems.pdf).



### CMS Links

 * [21 java based content management systems](https://dzone.com/articles/top-21-java-based-content)


### On CSS 

 * Adam Detrick [Write less css](https://www.youtube.com/watch?v=y2j6r5V67bY)  talks at Coding Techt about using utility classes to reduce the amount of css. He mentions the [css-specifity calculator](https://specificity.keegan.st),  I. Grigorik [deciphering the critical rendering path](https://calendar.perfplanet.com/2012/deciphering-the-critical-rendering-path/) from 2012, recommends to read [Content & Display Patterns with Expressive CSS](http://johnpolacek.com/content-display-patterns/) by John Polacek (2016-03) and [Bridging the gap between developers and designers](https://www.youtube.com/watch?v=ciG-A_1FyVg) from Kaelig Deloumeau-Prigent@dotcss 2014, mentions [style dictionary](https://amzn.github.io/style-dictionary/#/) a css build tool to document from source 

### Links on Dart and code
Flutter & Web - Unite your code and your teams (DartConf 2018)
 * Hey let us unite [Web + Android + iOS](https://medium.com/@john.p.ryan4/sharing-code-on-ios-android-and-web-85e8ed7dfccd) about the switch to dart for web and mobile (flutter)
 * http://apptree.cloud/blog/ more on their company blog
 * http://misko.hevery.com/2008/11/11/clean-code-talks-dependency-injection/

[Five API Usability Lessons from Flutter](https://www.youtube.com/watch?v=rXiWXWV1Ht4&list=PLOU2XLYxmsIIJr3vjxggY7yGcGO7i9BK5&index=24) (DartConf 2018)
For a good UX using an API you have 3 ingredients: the api, the tooling and the documentation
 * Reduce context switching: provide information inside the IDE (source code with examples)
 * Speak your user language: use names that have meaning: ListView instead of Block
 * Help build mental model: for example visualize the conceptual model (Animation-Api illustrated with recorder-buttons and a graph)
 * Enable programming by example
 * Promote recognition rather than recall: `Colors c = Colors.green[400]` requires recall, using `Colors c = Colors.green.shade400` is easier to recognize and enables autocomplete, an IDE can augment this with a preview of the color.

[Nomnom-App: Let's live code in Flutter](https://www.youtube.com/watch?v=iflV0D0d1zQ&index=3&list=PLOU2XLYxmsIIJr3vjxggY7yGcGO7i9BK5)   (DartConf 2018)

 * Code of the tinder for restaurant app that was demoed in the video: [nomnom app on github](https://github.com/mjohnsullivan/nomnom)


## Entries from 2012

* [Splitbutton-Example](http://jsfiddle.net/SF8LN/25/) by using  [medialize context menu](http://medialize.github.com/jQuery-contextMenu/demo.html). For some background see the [related discussion](https://github.com/medialize/jQuery-contextMenu/pull/17#issuecomment-3222934)
* Knockout examples
* [Knockout Shopping cart](http://jsfiddle.net/PESyr/19/)
* [Knockout dynamic templates](http://jsfiddle.net/hy4RP/28/) and link to others examples
* [Knockout setting css](http://jsfiddle.net/BPmUx/14/)
* [Bootstrap dropdown as splitbutton and form tag inside menu](http://jsfiddle.net/EtEPJ/6/)
* [Adding and removing a textarea on click - not 100% working](http://jsfiddle.net/bSNbq/8/show/) you have to click two times on the second last paragraph.

## Links
* [iwantaneff.in has lots of nice plugins and demos](http://iwantaneff.in/repo/)
* [Using Combobox from Telerik Kendo and custom template](http://jsfiddle.net/nDS3S/16/)
* [Chosen is a JavaScript plugin that makes long, unwieldy select boxes much more user-friendly](http://harvesthq.github.com/chosen/)
* [http://www.toptensoftware.com/markdowndeep/implementation](Markdowndeep - WinForms with unit test to handle markdown)

### Misc links to read 
* [Dapper](http://code.google.com/p/dapper-dot-net/) and other [Stackoverflow open source projects](http://blog.stackoverflow.com/2012/02/stack-exchange-open-source-projects/)
* [Service Stack Examples](https://github.com/ServiceStack/ServiceStack.Examples/)
* [Service Stack Performance](http://www.servicestack.net/overview.htm), [Performance Table](http://www.servicestack.net/benchmarks/NorthwindDatabaseRowsSerialization.1000000-times.2010-02-06.html) and a second [Json serialization test](http://theburningmonk.com/2011/08/performance-test-json-serializers/), [Service Stack Architecutre](https://github.com/ServiceStack/ServiceStack/wiki/Architecture-overview)
* [Secure Asp.Net (outdated entry)](http://msdn.microsoft.com/en-us/library/ff649255.aspx)
* [SQL Connection encrypted](http://stackoverflow.com/questions/3674160/using-encrypt-yes-in-a-sql-server-connection-string-provider-ssl-provider)
* [SQL Server 2012 Encryption](http://msdn.microsoft.com/en-us/library/ms131691)
* [network-security-protocols-ipsec-vs-tlsssl](http://www.k2esec.com/secure-communications/network-security-protocols-ipsec-vs-tlsssl-vs-ssh-part-ii)
* [Pet Store 2.0 Introduction](http://www.oracle.com/technetwork/articles/javaee/index-140246.html) and [download Pet Store 2.0](http://www.oracle.com/technetwork/java/index-136650.html) 


### WebGL / 3d demo
* [3d viewer](http://www.chromeexperiments.com/detail/3dfileio/?f=webgl)
* [3d demo](http://3dfile.io/)  from [Company 3d viewer](https://www.teamplatform.com/)

# HTML Notes

## Accessibility

 1. button: [just use button](https://www.youtube.com/watch?v=CZGqnp06DnI&list=PLNYkxOF6rcICWx0C9LVWWVqvHlYJyqw7g&index=26) because tabindex, disabled, focus, synthetic click (space, enter), inert polyfill 
 2.  