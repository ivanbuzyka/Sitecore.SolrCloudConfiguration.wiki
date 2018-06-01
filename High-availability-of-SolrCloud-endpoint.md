# Making SolrCloud endpoint high available

In Sitecore you can configure only one Solr endpoint. You can configure to be that one of the Solr Cloud nodes. But what if that node fails?
The answer for this question - to have some network facility to forward requests to healthy Solr nodes.
In terms of Azure there are several of them that can be used:

* Azure Application Gateway
* Azure Load Balancer
* Azure Traffic Manager

//tbd