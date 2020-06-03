The following chapter describes the different processes needed in the Lead Management, starting with the As-Is process, the To-be Process, the chatbot dialog, its decision logic, and finalizing with the Face recognition.

# AS-IS Process:
We started modeling the AS-IS process to get a deeper understanding of the main challenges along the process following clients' needs.
The AS-IS process described below helped us to identify the processes that can be improved and automatized.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/AS-IS%20Process%20V.2.png" alt="AS-IS Process" width="800">


# TO-BE Process
After identifying the Lead Management process's pain points, an improved (to-be) process is developed. The goal is to minimize the effort for the leads and reducing non-necessary steps through automatization of some tasks. For instance, the inclusion of a chatbot to determine the lead's requirements and the possibility to use face recognition to sign a contract. The process can be started from the "Car Advise" Website:

https://virabile.myhostpoint.ch/

Below the to-be process.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/FinalToBe.png" alt="TO-BE Process" width="800">

# Chatbot Dialog
Since we wanted to adjust our AS-IS process, we use Dialogflow as a tool to create a chatbot. Dialogflow allows us to capture information in a user-friendly, intuitive, and natural conversation. We will simulate a human-computer interaction with natural language conversation to help the leads in the car configuration process. 

Our goal is to improve the existing process by making it more enjoyable, intuitive, and faster. The improvements should lead to a higher conversion rate of marketing leads to sales qualified leads.

When accessing the website from "Volkswagen," the customer can use chatbots to identify the car model based on an automated requirements analysis. Once landing on the main page of "VW," the ChatBot will pop up and guide the customer through a series of crucial questions to configure the car or ask for a test drive. At the end of the conversation, the chatbot will ask the customer to confirm the configuration or test-drive inquiry. It will ask whether the customer is willing to use face recognition when signing the contract.

The data collected will then be sent to the car dealer closest to the lead's address. The dealership's sales agents will use the information as a basis for more detailed customer requirements analysis to consult the lead in finding the best car model type, add-ons, accessories, etc.

In order to get to help on how to use "Dialogflow," please [click here](https://dialogflow.com/docs)

## Dialogflow Entities

To capture and usefully categorize the lead's preferences and data, several custom and system entities are used in Dialogflow. 

Custom Entities

* @Color_List is used to capture the lead's color preference of the car. It includes most commonly used colors as found in https://simple.wikipedia.org/wiki/Colour
* @Engine contains the three most common engine types gasoline, diesel and electric, and several corresponding synonyms.
* @Purchasing_Motive contains a list of main potential reasons for purchasing a car. The values correspond to AMAG's CRM system of the same step in the sales process.  
* @Special_Req contains two questions regarding the unique requirements of the customer. The values correspond to AMAG's CRM system of the same step in the sales process. 
* @Travel_Type contains a list of the various traveling situations, such as "City," "Highway" or "Offroad" which might significantly impact the decision for a specific model. It further includes various synonyms. The values correspond to AMAG's CRM system of the same step in the sales process. 
* @User_RequestType contains the two possible types of requests/inquiries the lead may have: Offer or Test drive. It also includes various synonyms to enable a natural conversation with the chatbot. 
* @Vehicle_Users contains four categories indicating how many people will be transported with the car. The values correspond to AMAG's CRM system of the same step in the sales process. 

System Entities

* @sys.geo-city, @sys.given-name, @sys.last-name, @sys.zip-code, @sys.email are used to store the lead's respective data inputs.

## Dialogflow Intents

### Welcome Intent
Greets the lead and inquires the first name. Inquires whether the lead needs assistance for a car configuration or directly wants a test drive to trigger the next adequate intent. Required entity: @sys.given-name

### Configure Car Intent

This intent guides the lead through a series of questions to understand their requirements for a car purchase. The responses are categorized within the entities. The entity categories are submitted to Google Sheets via Integromat and a webhook including the session ID. Within Google Sheets, the calculation is performed based on the inputs provided by the chatbot and the model suggestion returned through a response webhook. Entities: @Purchasing_Motive, @Travel_Type, @Vehicle_Users, @Special_Req, @Engine, @Color_List

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/configure_intent_02.gif" width="400">

### Offer Intent

Within the offer inquiry intent, Sir Chat-A-Lot guides the lead through a series of questions to gather contact data. The inputs are used to determine the dealer that is located closest to the lead. The data is again transferred to Google Sheets. A calculation is performed based on the smallest distance between the input coordinates of the lead and the available dealers. The closest dealer is submitted back to the chatbot. Entities are @sys.last-name, @sys.zip-code, @sys.geo-city, @sys.email

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/offer_intent_02.gif" width="400">

### Testdrive Intent

Within the test drive inquriy intent, Sir Chat-A-Lot guides the lead through a series of questions to gather contact data. The inputs are used to determine the dealer that is located closest to the lead. The data is again transferred to Google Sheets. A calculation is performed based on the smallest distance between the input coordinates of the lead and the available dealers. The closest dealer is submitted back to the chatbot. Entities are @sys.last-name, @sys.zip-code, @sys.geo-city, @sys.email

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/testdrive_intent_02.gif" width="400">

# Decision Logic

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Integromat_chatbot_%23.PNG" width="600">

The chatbot is connected to Google Sheets through Integromat using webhooks. The router determines the lead's intent and writes the data in to the according sheet. Calculations are performed in Google Sheets and returned to the Chatbot based on the session IDs using webhook responses. Each connection will be described in detail in the following sections. 

## 1 Started Chats

This webhook transfers the session ID with a timestamp to the Google Sheet "Incoming_Chat" the moment a lead enters their name. This webhook is used purely for reporting purposes. It provides the basis for conclusions such as amount of charts started, and how many are concluded with a lead, or whether there are popular times and dates the chats are started. 

## 2 Configuration Intent

Filtering through the intent's display name, all configuration inputs provided by the lead are transferred through this webhook and written into the Google Sheet "Incoming_Configuration" including a timestamp, session ID and each of the entities' input by the lead (@Purchasing_Motive, @Travel_Type, @Vehicle_Users, @Special_Req, @Engine, @Color_List). The inputs are transferred to the Sheet "ScoringCalc". 

In "ScoringCalc", a calculation is performed based on the lead's responses to determine the optimal vehicle for recommendation. A Vlookup for every model is performed to the sheet "ScoringInput" returning the model's correspondig value for the lead's response in each entity. 

ScoringInput: 

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/ScoringInput.PNG" width="250">

ScoringCalc:

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/ScoringCalc.PNG" width="500">

Calculation example for the Polo Score:

`=VLOOKUP(Incoming_Configuration!C2,ScoringInput!A:B,2,FALSE)+VLOOKUP(Incoming_Configuration!D2,ScoringInput!A:B,2,FALSE)+VLOOKUP(Incoming_Configuration!F2,ScoringInput!A:B,2,FALSE)+VLOOKUP(Incoming_Configuration!G2,ScoringInput!A:B,2,FALSE) + VLOOKUP(Incoming_Configuration!H2,ScoringInput!A:B,2,FALSE)`

Calculation of the model recommendation: 

`=IFERROR (ifs(and(B2>C2 , B2>D2, B2>E2), "Polo", and(C2>B2 , C2>D2, C2>E2), "Golf", and(D2>C2 , D2>C2, D2>E2), "Touareg", and(E2>C2 , E2>C2, E2>D2), "ID.3"), "Golf")`

`IFERROR` serves as a fallback in case there are two models with equal rating, recommending, in that case, the model Golf as it represents the all-round-vehicle of the Volkswagen brand. 

Returning the model recommendation for the corresponding ID:

`select F
where "{{2.session}}" = A`

Webhook response: 

`{"fulfillmentText" : "Thank you for answering the questions. Based on the requirements analysis, I suggest you the model {{Recommendation (F)}}. Would you like a non-binding offer for a brand new, shiny {{2.queryResult.parameters.color}} {{Recommendation (F)}}? Or would you like to test drive the {{Recommendation (F)}}?"}`

The webhook response returns the calculated recommendation from column F for the corresponding session ID to the chatbot. For a more authentic dialog experience, the response further references back to the lead's preferred color. 

To adjust the decision logic to our process modeler in camunda, we have created a scenario in Integromat that retrieves the recommended model from the conversation between the customer and Sir-Chat-A-lot

The scenario looks like that:
<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Customer%20required%20Analysis.png" width="400">

## 3 Test Drive Intent

Filtering through the intent's display name all test drive inquiry inputs provided by the lead are transferred through this webhook and written into the Google Sheet "Incoming_TestDrive" including a timestamp, session ID and each of the entities' input by the lead (@sys.last-name, @sys.zip-code, @sys.geo-city, @sys.email). 

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/TestDrive.PNG" width="600">

In "Incoming_TestDrive," a calculation is performed based on the lead's ZIP and city to determine the dealer who is closest to the lead's residence and returned in column H, "RecommendDealer." Values for geographical latitude and longitude corresponding to the lead's ZIP and city are retrieved from the sheet "GeoData." The sheet "GeoData" contains all values for longitude and latitude, as provided by the Swiss Bundesamt für Statistik: [Source](https://opendata.swiss/de/dataset/amtliches-ortschaftenverzeichnis-mit-postleitzahl-und-perimeter). The sheet "DealershipTestDrive" contains all authorized dealers including ZIP and City and their respective longitude and latitude. 

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/DealershipsTD.PNG" width="600">

Using latitude and longitude is possible to calculate the column `Distance` between two locations in meters through the following formula:

`=2 * 6371000 * ASIN(SQRT((SIN(($O$1*(3.14159/180)-J2*(3.14159/180))/2))^2+COS($O$1*(3.14159/180))*COS(J2*(3.14159/180))*SIN(((I2*(3.14159/180)-$N$1*(3.14159/180))/2))^2))`

`N1` and `O1` refer to the longitude and latitude of the most recent lead. For example, `N1` is determined by the formula `=VLOOKUP(MAX(Incoming_TestDrive!I: I), Incoming_TestDrive!I: J,2)`. `Rank` ist determined by `=RANK(L2, L:L, true)`. The dealer with rank 1 is closest to the most recent test drive lead's residence. The corresponding dealer is transferred to the sheet "Incoming_TestDrive" in column `H` with the formula `=VLOOKUP(1, DealershipTestDrive!A: E,5, false)`.  

"RecommendDealer" is always calculated for the most recent lead due to the nature of the calculation, which requires a ranking input table. To display the RecommendDealer for every lead, there would need to be a table for each inquiry. In DAX, this operation could be performed by defining a variable using `SUMMARIZE` to generate an input table, including the ranking calculation for each row. However, Google Sheets does not offer this functionality. 

Returning the dealer recommendation for the corresponding ID from "Incoming_TestDrive":

`select H where "{{2.session}}" = B`

Webhook response:

`{"fulfillmentText" : "Thank you for submitting your contact details, {{2.queryResult.outputContexts[].parameters.givenName.original}}  {{2.queryResult.outputContexts[].parameters.lastname.original}}. You will be shortly contacted by {{RecommendDealer (H)}}."}`

The webhook response returns the calculated recommendation from column H for the corresponding session ID to the chatbot. For a more authentic dialog experience, the response further references back to the lead's first and last name. 

## 4 Offer Inquiry Intent

Filtering through the intent's display name all offer inquiry inputs provided by the lead are transferred through this webhook and written into the Google Sheet "Incoming_OfferInquiry" including a timestamp, session ID and each of the entities' input by the lead (@sys.last-name, @sys.zip-code, @sys.geo-city, @sys.email). 

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/offerinq.PNG" width="600">

In "Incoming_OfferInquiry," a calculation is performed based on the lead's ZIP and city to determine the dealer who is closest to the lead's residence and returned in column H, "RecommendDealer." The calculation functions are analog to the "Test Drive Intent." The only difference is that instead of "DealershipTestDrive," "DealershipOffer" is used as an input to calculate the closest dealer. This allows the differentiation of the available dealers for test-drives and offers. 

Returning the dealer recommendation for the corresponding ID from "Incoming_OfferInquiry":

`select H where "{{2.session}}" = B`

Webhook response:

`{"fulfillmentText" : "Thank you for submitting your contact details, {{2.queryResult.outputContexts[].parameters.givenName.original}}  {{2.queryResult.outputContexts[].parameters.lastname.original}}. You will be shortly contacted by {{RecommendDealer (H)}}."}`

The webhook response returns the calculated recommendation from column H for the corresponding session ID to the chatbot. Again, the response references back to the lead's first and last name for a more relatable chatbot experience. 

# Create and send offer to a customer
After performing a customer's required detailed analysis obtained from the chat conversation with "Sir-chat-a-lot." We decided to automatize this process by creating a pdf form of the offer in "Formstack Documents," then, we created an Integromat scenario, which helps us to send an email to the customer with the corresponding pfd offering.

In order to generate a pdf, we used "Formstack documents." "Formstack documents" is a pdf generator that allows us to create templates, like in our case, an offer. We used some syntax to be able to fill in the document in later use. We connected Formstack with Google Drive in order to store every single offer we have created.

The following template was defined:
<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Form%20stack%20offer%20creation.png" width="600">

The Offer prototype includes numerous input fields that provide dynamic features, such that the created offer can be personalized.

After creating the template, we connected our offer to Google drive. See the following image:
<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Form%20Stack%20google%20drive%20connection.png" width="600">

In integromat the following scenario was created:
<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Offer%20Scenario.png" width="600">

We created a webhook that allows us to obtain an URL to connect to our modeler process in camunda. Then we linked the webhook to the same google sheet used for the chat conversation with the chatbot. We map the google sheet to be able to fill in the form. The google sheet map was defined as follows:

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Google%20sheet%20offer%20mapping.png" width="400">

When filtering the google sheet, we filtered the chat ID to be equal to the variable responseId generated from the chatbot. In that way, our search rows become dynamic.


Likewise, we used the information contained in the google sheets to fill in the pdf form. We previously connected the pdf form we wanted to use and then start to fill in the dynamical document. The following image will show you an idea of how we fill in the document.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/FormStack%20offer%20mapping.png" width="400">

Then, we used an HTTP that will get the URL file from the "Formstack document" to be able to attach the document to the email. Without using the HTTP, it would not be possible to get an attached file.

Finally, we used our Gmail account to send the email. The following pictures will show you how we define the parameters to be filled in.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Email1.png" width="400">

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Email2.png" width="400">

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Email3.png" width="400">

# Message from Customer
Since we have sent a message to the customer with the proposed offer, we are expecting an answer back to get either a confirmation of acceptance, requesting a second offer, or not wanting an offer any longer. If the answer from the customer cannot properly parse, a sales agent must manually check the email response from the customer in order to follow the verification of the offer trough the face recognition system we created (see next section).

Therefore, we simulated three possible outcomes of the emails. 

**If the customer accepts the offer, the following email was created:**

"Dear {$Employee},

Thank you for your email. I accepted your offer by signing it through the link you provide me.
I am looking forward to hearing from you.

Best regards,

{FirstName} {LastName}"

**If the customer does not accept the offer, the following email was created:**

Dear {$Employee},

Thank you for your email. I am sorry, but I do not accept your offer. Could you please send me a second offer? Thank you.

I am looking forward to hearing from you.

Best regards,

{FirstName} {LastName}


**If the customer does not want a new the offer, the following email was created:**

Dear {$Employee},

Thank you for your email. Since this is the second email with your offerings, and I am still unsure about this decision. I would kindly ask you not to send me a new offer. Thank you.

Best regards,

{FirstName} {LastName}


These templates are necessary to parse the answer of the customer in Integromat. We created a webhook that is linked with the email we create to send the offer.

The following picture, shows our scenario from Integromat:

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Accepted%20Parser.png" width="400">

Here are the text parsers we used to parse the emails:

**Accepted Parser:**

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Email%20response.png" width="400">

**Not Accepted Parser:**

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Not%20Accepted%20parser.png" width="400">

**Not new offer Parser:**

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Not%20new%20offer%20parser.png" width="400">

Finally, we created three different HTTP requests that send the information to our process in camunda to follow the decision of the customer.

Here is one example of the http request:

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Email%20response%20http%20request%201.png" width="400">

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/Email%20response%20http%20request%201.2.png" width="400">


# Face recognition
Customers need to sign their contract in some way. With this approach, this happens through a website. Like this, Customers can sign their contracts fully digitally. The identification is through the face-API javascript library. That means that the identification is conducted directly in the client. Although it is impressive that it is possible to make this identification on the client-side, in reality, this would not be done, of course, as a secure identification would not be possible. The rest of the demonstration is developed in HTML, CSS with the Bootstrap Framework and PHP. 
To keep the project concise, the same google spreadsheet is used for storing the identification data like the chatbot data. To achieve this, the Google Spreadsheet API is used to store successfully identified customers.

The identification starts by filling out the form. It includes First name, Last name, and the upload of the driver’s license. Those fields are all required. Once finished, with a click on the Next button, the data is processed, and the customer is redirected to the contract page on which the actual identification will happen.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/AuthPage.png" width="700">

***

The customer needs to activate his or her camera so that website can start the identification. Once activated, the camera images are showed on the screen. On the example image here, the black part would show the webcam video. The customer is informed, to look directly to the camera and click then on “sign now”. In the background, this creates a picture for the identification. 

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/IdentificationPage.png" width="600">


***

When the identification is successful with a certain amount of security reached, the customer will be redirected to the success page, and the clerk can deliver the car. If that not the case, the customer is informed that the process was not successful, and the website proposes to try it again.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/SuccessPage.png" width="600">

# Reporting

We have connected the Google Sheets File to PowerBI to perform various analyses around the process in a dashboard.  

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/ReportingDashboard.PNG" width="600">

Performance Indicators:
* No. of Chats = Sum of started chats
* No. of Leads = Sum of test drive inquiries and offer inquiries
* No. of Face Recognitions = Sum of Face Recognitions with “Success” = “True”
* Conversion Chat to Lead = No of Leads / No of Chats

Dimensions:
* Model
* Geography
* Date
* Time

Data model: 

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/ReportingDataModel.PNG" width="400">

The Dashboard allows us the following insights: 
* Are we on track with our targeted chat to lead conversion?
* Do we need to adjust the calculating model logic? Are the recommended models plausible in their ratios?
* Where do our leads come from? Do we need to expand in certain Swiss areas?
* How do the Leads fluctuate in time? This insight might help us in allocating resources to follow up on the leads.
* Are there specific hours where chats are started more frequently? This insight might help us in allocating resources to follow up on the leads.