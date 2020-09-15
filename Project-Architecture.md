The system structure is divided into three parts:

1. **Frontend**: This block of the architecture allows users to interact with the whole application's services, it contains GUI.
2. **Homeless**: This block of the architecture is the broker between Frontend block and Homel_i blocks.
3. **Homel_i**: These blocks of the architecture are the services offered to users. Each block allows users to take advantage of a different service.

## Frontend
The Frontend block is realized in VueJS, Javascript, Bootstrap, CSS, HTML. The GUI created interacts with the broker block using REST APIs and it's responsive. This block supports multilingual, in particular: English, Italia and Arabic. 

## Homeless
The broker block offers REST APIs able to sort requests from users to the requested service using AMQP (RabbitAMPQ). AMQP producer uses a direct type exchange to route messages that contain user's data useful to the requested services, inserted by a form in the Frontend.

## Homel_i
This block receives the user's data by AMQP from Homeless server. It generates a pdf using data obtained from the user, then the file created is sent by email to the user who made the request. The pdf template is created using an intermediate markdown file: this is generated in the phase of startup starting from .docx files in the models' folder.

Frontend block and Homeless block both interact with a database, in particular with MongoDB.
It contains documents that represent nodes of the Q&A decision tree, and each document is made of:

* previousQuestion: it represents the reference to the father node.
* templateId: it represents the identification code of the document that has to be generated.
* question_id: it represents the identification code of the question.
* text: it represents the text of the question.
* language: it represents the language of the question.
* nextQuestions: it represents references to children nodes. 
* pathPreviewPdf: it represents the path to show the document preview that will be generated.










 
