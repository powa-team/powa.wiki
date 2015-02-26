# Moving Fast and Breaking Things

When we launched the PoWA project in 2014, we decided to release the project very early and see where it would lead us to. Over the last few month, we took same time to analyze the situation, we looked at the users feedback and we tried to imagine how the PoWA project would interact with the other monitoring and performance tools we're workign on, especially [OPM](), [pg_stat_kcache]() and [pg_qual_stats]() 

We came to the conclusion that in order to move forward, we had to make a lot of disruptive technical choices. 

* We're splitting the project in 2 sub-projects : The PostgreSQL extension is now called [PoWA-archivist]() and the graphic interface is now called [PoWA-web](). 

* We're switching to [Semantic Version](http://semver.org/) to avoid dependency nightmares. In particular, you will have the guarantee that minor versions of the sub-modules are compatibles. for instance, [PoWA-archivist] 2.0.1 will be compatible with [PoWA-web] 2.0.9

* We're dropping the [mojolicous](http://mojolicio.us/) web framework in favour of [tornado](http://www.tornadoweb.org/). There's a lot we could say about this, but in a nutshell we found that mojolicio.us release cycle is too erratic for us and switching to Python makes it easier to open the 
project to other contributors. And yes this means we rewrote entirely the GUI code from scratch.

* We're dropping support for PostgreSQL 9.3 and from now the new version of PoWA will only work with version 9.4 and later. This was a hard choice but if we want to implement ground-breaking feature like the [[Missing Index Finder]], we need to use the latest capacities of PostgreSQL. That being said, we will continue to maintain PoWA v1.2 and you can continue to use it on your PostgreSQL 9.3 servers.

* We're allowing multiple source of stats. So far PoWA is able to collect stats from 3 different extensions : [pg_stat_statements](http://www.postgresql.org/docs/current/static/pgstatstatements.html) ,  [pg_qualstats](https://github.com/dalibo/pg_qualstats) and [pg_stat_kcache](https://github.com/dalibo/pg_stat_kcache). If you've developped a stat extension for PostgreSQL, integrating it into PoWA should be a [piece of cake](http://powa.readthedocs.org/en/latest/powa-archivist/development.html#integration-with-powa).
 
We know that all these changes may be confusing, especially for people using PoWA with PostgreSQL 9.3. However we believe that the disruptive changes we're making now will enable us to build a great tools in the forthcoming months. 

If you have any question about the PoWA project, how we work and where we're going, please join us on the [powa-users mailing list](https://groups.google.com/forum/?hl=fr#!forum/powa-users) !


