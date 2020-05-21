The following chapter describes the different processes needed in the Lead Management, starting with the As-Is process, the To-be Process, the chatbot dialog, its decision logic and finalizing with the Face recognition.

# AS-IS Process:
We started modeling the AS-IS process to get a deeper understanding of the main challenges along the process in accordance with clients' needs.
The AS-IS process described below helped us to identify the processes that can be improved and automatized.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/AS-IS%20Process.png" alt="AS-IS Process" width="600">


# To-BE Process
After identifying the painkillers of the Lead Management process, an improved(to-be) process is developed. The goal is to minimize non-necessary steps through automatization of some tasks. For instance, the inclusion of chatbot and face recognition to sign a contract. Below the to-be process.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/To%20be%20Process%20v03.png" alt="AS-IS Process" width="600">

# Chatbot Dialog
Since we wanted to adjust our AS-IS process, we use Dialogflow as a tool to create a chatbot. Therefore, we will simulate a human-computer interaction natural language conversation to help the customer in the car configuration process. 

Our goal is to improve the extisting process by making it more enjoyable and faster. When landing in the website from "Volkswagen" the customer had the possibility to use the chatbot to accelarate the process...


Once landing in the main page of "VW" the ChatBot will pop-up and will guide the customer through a series of key questions in order to configure the car or ask for a test drive. At the end of the conversation, the chatbot will ask the customer to confirm the configuration or Test drive appointment, and it will ask whether the customer is willing to use face recognition when signing the contract.

The data collected will be then send to a car dealer and he/she will use it to provide further detailed analysis to suggest a customer the best car option, regarding his/her budget, model type, add-ons, etc.

In order to get to help on how to use "Dialogflow", please [click here](https://dialogflow.com/docs)

# Decision Logic

# Face recognition
Customers need so sign their contract in some way. With this approach, this happens through a website. Like this Customers can sign their contract fully digitally. The identification is through the face-api javascript library. That means that the identification is conducted directly in the client. Although it is impressive, that it is possible to do this identification on the client side, in reality, this would not be done of course, as a secure identification would not be possible.

<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/AuthPage.png" width="700">
<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/IdentificationPage.png" width="700">
<img src="https://github.com/DigiBP/DigiBP_RacletteDuValais/blob/master/Images/SuccessPage.png" width="700">
