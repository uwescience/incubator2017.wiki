The ultimate goal of the National Water Watch project is to use the tools created during the Incubator to determine if there has been detectable changes in the quality and chemistry of surface waters in the US for the last 30 years due to impacts from global climate change.

The project uses data from the National Water Quality Portal, which is a "portal of portals" that contains a lot of information in highly heterogeneous formats. Catherine has developed a powerful backend to deal with these data. The API uses Amazon web services, in which EC2 instances are initiated through Jupyter, and the data are stored in an S3 bucket and backed up using Git. Data has been compiled for the following important watersheds in the US: Columbia river, upper Mississippi River, Hudson River, Colorado River, and Brazos River. In addition to the Incubator tool development, she has also compiled detailed information on different groups of potentially optically retrievable active constituents in the water quality data. Current the web client interface allows users to query mainstem water quality data, including sample number, temperature, pH, and dissolved oxygen.

In the second half of the Incubator, the following goals will be pursued:
* Refine algorithms to deal with complex and un-intuitive data sources, such as table within tables and mixed data types, in order to pull real numbers out into the database.
* Construct linear referencing capability in the database, in which all metadata are preserved and can be referenced with respect to the river mouth so that it is easy to understand location of data sources in the water network.
* Data backup
* Data visualization
