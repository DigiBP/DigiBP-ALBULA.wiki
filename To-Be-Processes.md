Initially the team designed one to be business process to cover the registration and the actual labor processes. However, there is a fair amount of time between the completion of registration and the actual labor start. This could be days or weeks. In order to improve the process logic the team finally split the original process into two separate processes:

- registration process: pregnant women can register themselves for labor
- birth process: the actual giving birth process

The biggest advantage of having two separate processes is the modularity. The processes can be applied chronologically for the project purpose. At a later point the registration module can be applied for any hospital registration with some potential minor adaptation if required.

We would like to show you the to be processes with a process description:

Registration process
<a href="https://github.com/DigiBP/DigiBP-ALBULA/blob/master/src/main/image/To%20Be%20Registration.png"><img src="https://github.com/DigiBP/DigiBP-ALBULA/blob/master/src/main/image/To%20Be%20Registration.png" alt="To-Be-Registration"/></a>
Close to the labor pregnant women have the option to register for the birth use Dialogflow in Facebook, a conversation with the chatbot will take place including recording key information for making an assessment appointment, the receptionist will check if the information required for the appointment making is complete. If that is the case, they will get an appointment. If not, the receptionist will follow up with the patients by calling them until the information is complete for making appointment. On the appointment day pregnant women will come to the hospital to meet a midwife face to face to do some check up, talk about the birth plan and do the assessment of the birth pathway. The midwife will measure the blood pressure (systolic and diastolic), blood sugar level for diabetes, read age and the BMI values which is calculated after the chatbot conversation by the system. Based on the results the system will indicate the pathway, either obstetrician (red) or midwife led (green) pathway. If green pathway, the birth plan will be stored after the appointment. If red pathway, the midwife will call an available obstetrician to join the assessment meeting to make sure that all the potential issues and concerns from the patients are addressed accordingly. 


Birth giving process
<a href="https://github.com/DigiBP/DigiBP-ALBULA/blob/master/src/main/image/To%20Be%20Birth%20Giving.png"><img src="https://github.com/DigiBP/DigiBP-ALBULA/blob/master/src/main/image/To%20Be%20Birth%20Giving.png"/></a>
On the Labor Day the women who choose to have face recognition service arrive at the hospital. Their faces will be taken by a camera at the entrance. They are informed about the location and the usage of the camera in the assessment appointment. After face detection, the system will recognise if the patients belong to green or red pathway. An alert mail will be sent to midwife and nurse, if green pathway. In case of red pathway, an alert email is sent to obstetrician, midwife and nurses. A nurse will go to pick the patient up and prepare her for the birth. Another nurse will prepare the room and equipments. In case red path doctor, midwife, nurses and patient will meet in the birth room to assist her with birth. Hopefully, soon we will hear the first cry of a new life. 

[Home](https://github.com/DigiBP/DigiBP-ALBULA/wiki)