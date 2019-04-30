Welcome to the QuadientWiki!

This document will explore different ways of following a specification to build a product, it will look at tips and tricks for using Quadient Inspire and complete one of the Assessments Quadient assigns in their ‘Inspire Designer Basic’ qualification.

## Basic Certification 3

In the file this document is contained in you will see ‘BillingInformation.pdf’. Take a look, this is what we will be building together. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/FinishedProduct.png" width="60%" height="60%">


You will note that there are 4 different customers with individualised bills; Jesse Jameson, Robert Nelson, Ghandalf Smith, and Sandra Wilkinson. Jesse only has bills for calls, whereas Robert is billed for both calls and internet connections, so we will have to be careful when we create this document to make sure each person only sees headings for bills they are subscribed to.

### Data

In your Quadient Training folder you will see a ‘Telecom.txt’ text document. This will contain all the data we will need to look at for the document we will create.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/TelecomData.png" width="60%" height="60%">


If you open the document you will see all the different customers and the calls and/or internet they are due to be billed for. This format is called fixed-length But this information is of no use to us in this format. Let’s begin by organising this data. 

### Getting Started

So we’ve seen what our ‘Client’ is looking for and we’ve looked at the data we’ll be using, time to open up our Inspire Designer.

Let’s open up ‘Data Input’, you will see this in the Modules tree, the expandible list of all the available modules for any workflow.

Data Input reads data from flat types of data file (records that follow a uniform format. A file that is simple. A flat file can be a plain text file, or a binary file). 

Double click or drag the Data Input onto the workflow.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInput.png" width="60%" height="60%">

Now double click the Data Input module to examine its properties.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputSettings.png" width="60%" height="60%">

This is where we will import our data. Click the three dot icon to locate the data file. Select the ‘Telecom.txt’ file found in the ‘Quadient Training’ folder. We have now imported our data. 

Now we must choose a ‘Root array name’, it is recommended you choose something that represents the data well. A good example might be ‘Telecom’ for a root array name. 

Finally we must choose a ‘File type’. For this data type we will choose ‘FixedLengthFields’. A fixed-length record is one in which every field has a fixed length. This will become more clear when we go onto the ‘Properties’ tab.

### Properties

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputProperties.png" width="60%" height="60%">

The above image shows the ‘properties’ tab of a fixed length record.

There will be several types of record. You will recall the completed document had 3 types of data, the details of the sendee, the calls and the internet data. Therefore you must select ‘Multiple record types’. 

Then select ‘Creates new key’, this is shown by the arrow in the below image

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/DataInputPropertiesArrow.png" width="60%" height="60%">

We will need three keys for our three data types. The data type is the first word on each line of text, notice every line begins with either ‘ID’, ‘Call’ or ‘Net’, this tells us the data type of each line. Select the key field size as 2. 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/KeyValue.png" width="60%" height="60%">

Now let's look at all the fields inside the ID record, these can be seen in the ‘Data_Structure_Description.pdf’ inside the Quadient Training file. 

Select the ID record type and click the ‘Creates a new field’ button on the bottom right of the Properties tab. Name this first field ID, it must have a start position (called ‘Offset’) of 3 and a size of 10, as shown on the Data structure description PDF we just opened.

Looking at the PDF the second field is ‘Name’, so create another new field using the same button on the bottom left. Give this field an offset of 14 and a size of 16.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/KeyValueRecordDef.png" width="60%" height="60%">

This is what your tab should look like so far. If you complete the data input by following the PDF your data should look like the following: 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/KeyValueRecordDefComplete.png" width="60%" height="60%">

Great! Now the input module can understand our data. It is able to sort the data into record types and understand what each field in the record is referring to. For a more readable view of the data, select the ‘Data Structure’ tab.

### Connecting the Layout

Now we need to create the layout of the document. Once again we need to go into the Module tree, and under ‘Design Inputs’ select Layout and drag it onto the workflow.

Now select the node on the Data Input module and connect it to the left node on the Layout module as shown below.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/ConnectingLayout.png" width="60%" height="60%">

Now the DataInput is connected to the Layout so the Layout can access the data we have just inputted. 

### Layout

Let’s try and create the header as shown on the top of every page of the BillingInformation PDF we’re recreating 

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/HeaderComplete.png" width="60%" height="60%">

Double click on the Layout module to look at the current layout of the document. At the moment it is blank, but we can fix that!
Firstly we need to create a Flow Area, flow areas are intended to contain text flows and objects related to that flow.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/FlowAreaTool.png" width="60%" height="60%">

The flow area tool is the second icon in the toolbox. Select the flow area tool and draw a flow area by dragging your mouse across the page in the layout. Try to look at the above image of the header and create the flow area in the same position as the address box. Don’t worry if it isn’t just right, flow areas are easy to move. You should now have a box with a blue outline on your page.

To delete a flow area simply right click and select ‘delete’.

### Address

If you look at the layout tree on the left of the window. Under ‘Pages’, then under ‘Page 1’ you will see the flow area you have created. If you click your flow area in the Layout Tree you will see the corresponding flow area highlight on the page.

Select the flow area and you will see the position of your flow area display on the bottom left of the screen.

<img src="https://github.com/conniealeighton/QuadientWiki/blob/master/Images/FlowAreaCorrespond.png" width="60%" height="60%">

The brief for this project states the document we create does not need to be pixel perfect, so you can use your own judgement as to the size and position of the address flow area. You can either drag the flow area in the correct position or you can select the x and y coordinates in the flow area position tab, shown in the image above. To bring up this tab you just need to select the flow area you want to edit on either the displayed page or in the layout tree.

### Address Fill Style

Now our flow area needs to be filled in the same grey as shown in the PDF we are trying to recreate. To create a colour, in the layout tree select ‘FillStyles’. Right click on fill styles and select ‘Insert Fill Style’. Select your newly created fill style and select its type as ‘color’. Under the ‘Color’ heading select the dropdown and choose ‘Create New Color’. This will display a colour wheel. For the correct shade of grey choose:
R: 230
G: 230
B: 230

**Note: if you're ever struggling to find something in the layout tree, press F3 to bring up a search bar**

You have now created a fill style with the correct shade of grey. Now you can create a border for the address flow, and fill it with our newly created color. It is recommended you always name everything in your layout tree an easily recognisable name. To rename an object press ‘F2’ and type in what you would like to rename your object, for example ‘grey’. 

### Address BorderStyle

A border style can be used to specify: 

* Borders that employ line styles and fill styles and whose corners can be designed individually.
* Fill styles for backgrounds and shadow effects.
* Margins and offsets to control the placement of border styles
