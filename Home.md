# Welcome to the Caribou and Land Use Simulator wiki!
To use this wiki, please click on a topic listed in the sidebar to take you to the page describing that topic. We recommend that new users wanting to understand the structure and function of the Caribou and Land Use Simulator (CLUS) follow the numerical order of the topics.

Below is a brief description of CLUS.

## Caribou and Land Use Simulator Introduction
CLUS is a spatial, large-scale analytical model for simulating forest harvest and it's potential influence on other forest values (e.g., wildlife habitat). It was first designed to support the government of British Columbia's caribou recovery program, by providing a tool to spatially estimate future forestry and caribou habitat conditions under hypothetical, alternative forest management regimes. It has since been and will continue to be expanded and developed to examine other forest values. 

Fundamentally, the CLUS model is a forest harvest simulator with the ability to flexibly "constrain" areas of the landscape to simulate alternative forest management regimes. These alternative regimes constitute specified areas (i.e., 'zones') with defined forest attribute based targets (e.g., percentage area of a certain forest age). Thus, it can be used to test how alternative forest management policies spatially applied to various zones will influence the spatial distribution and rate (i.e., annual volume cut) of forest harvest. However, CLUS also includes various modules that provide caribou-specific indicators. Thus, the CLUS model can also be used to estimate the influence of alternative forest management regimes on caribou. Below we provide instructions for implementing a forest harvest scenario in CLUS. We provide the basic structure of the model, including data and parameter inputs needed to run the model.

The code in this github is open-source and provides a transparent record of the CLUS model. Anyone is free to download, reproduce and apply the model. However, this is not a self-contained piece of software. In particular, using CLUS as-is requires accessing our data management framework, or modifying the code here to work with your preferred data structure. The repository here also consists of code to create backend apps to develop CLUS model scenarios and review outputs. 


## Getting Help or Reporting an Issue
You can use our Wiki to help you with understanding the structure and functions of the CLUS model. We are also working on a [tutorial](https://github.com/bcgov/clus/blob/master/documentation/clus_quick_start_tutorial.md) that will describe the steps to get a basic CLUS model up and running. 

Once you are familiar with CLUS, if you have find any errors with the code, please submit them via the github  ["Issues"](https://github.com/bcgov/clus/issues) tab.

For more information on working with the CLUS team to use the CLUS model for a forest management problem, please don't hesitate to contact Tyler Muhly (tyler.muhly@gov.bc.ca), Acting Team Lead, Strategic Analysis, Forest Analysis and Inventory Branch, Office of the Chief Forester, Ministry of Forests, Lands, Natural Resource Operations and Rural Development.  

## Core Team
Tyler Muhly, Team Lead, Strategic Analysis, Forest Analysis and Inventory Branch, Office of the Chief Forester, Ministry of Forests, Lands, Natural Resource Operations and Rural Development

Kyle Lochhead, Ecological Modeling Specialist, Forest Analysis and Inventory Branch, Office of the Chief Forester, Ministry of Forests, Lands, Natural Resource Operations and Rural Development

Elizabeth Kleynhans, Ecological Modeling Specialist, Forest Analysis and Inventory Branch, Office of the Chief Forester, Ministry of Forests, Lands, Natural Resource Operations and Rural Development

## Contributors
Mike Fowler, Spatial Data Analyst, Forest Analysis and Inventory Branch, Office of the Chief Forester, Ministry of Forests, Lands, Natural Resource Operations and Rural Development

## License
Copyright 2020-2021 Province of British Columbia

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at 

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.