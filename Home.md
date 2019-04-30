Welcome to the QuadientWiki!

This document will explore different ways of following a specification to build a product, it will look at tips and tricks for using Quadient Inspire and complete one of the Assessments Quadient assigns in their ‘Inspire Designer Basic’ qualification.

## Basic Certification 3

In the file this document is contained in you will see ‘BillingInformation.pdf’. Take a look, this is what we will be building together. 

![Finished Product](https://github.com/conniealeighton/QuadientWiki/blob/master/Images/FinishedProduct.png)

You will note that there are 4 different customers with individualised bills; Jesse Jameson, Robert Nelson, Ghandalf Smith, and Sandra Wilkinson. Jesse only has bills for calls, whereas Robert is billed for both calls and internet connections, so we will have to be careful when we create this document to make sure each person only sees headings for bills they are subscribed to.

### Data

In your Quadient Training folder you will see a ‘Telecom.txt’ text document. This will contain all the data we will need to look at for the document we will create.

![Telecom Data](https://github.com/conniealeighton/QuadientWiki/blob/master/Images/TelecomData.png)

If you open the document you will see all the different customers and the calls and/or internet they are due to be billed for. This format is called fixed-length But this information is of no use to us in this format. Let’s begin by organising this data. 

### Getting Started

So we’ve seen what our ‘Client’ is looking for and we’ve looked at the data we’ll be using, time to open up our Inspire Designer.

Let’s open up ‘Data Input’, you will see this in the Modules tree, the expandible list of all the available modules for any workflow.

Data Input reads data from flat types of data file (records that follow a uniform format. A file that is simple. A flat file can be a plain text file, or a binary file). 

Double click or drag the Data Input onto the workflow.

![](https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInput.png)

Now double click the Data Input module to examine its properties.

![](https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputSettings.png)

This is where we will import our data. Click the three dot icon to locate the data file. Select the ‘Telecom.txt’ file found in the ‘Quadient Training’ folder. We have now imported our data. 

Now we must choose a ‘Root array name’, it is recommended you choose something that represents the data well. A good example might be ‘Telecom’ for a root array name. 

Finally we must choose a ‘File type’. For this data type we will choose ‘FixedLengthFields’. A fixed-length record is one in which every field has a fixed length. This will become more clear when we go onto the ‘Properties’ tab.

### Properties

![](https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputProperties.png)

The above image shows the ‘properties’ tab of a fixed length record.

There will be several types of record. You will recall the completed document had 3 types of data, the details of the sendee, the calls and the internet data. Therefore you must select ‘Multiple record types’. 

Then select ‘Creates new key’, this is shown by the arrow in the below image

https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputPropertiesArrow.png




