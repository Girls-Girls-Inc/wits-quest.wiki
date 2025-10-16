# External API Introduction

We have agreed to work with the Muscle Mommies Group to do our external API integration. They agreed to use our quest create API to allow them to create quests for visiting thrift stores, and we decided to use Upload Photos for future quest/treasure hunt completion.

[ThriftFinder_Project_Description_Formatted.pdf](https://github.com/user-attachments/files/22084549/ThriftFinder_Project_Description_Formatted.pdf)

# Aug 27

Meeting with both teams held on Aug 27 at 8PM

**Minutes Summary**: 
 

- They will be using our collectibles API as a reward system for their app.
- We are considering using their:
    - **Photo Journal API: Upload, retrieve, and manage photo entries** as our first choice.
    - Or **Location/Event Discovery API: Show pop-up thrift markets or events near the user** but we’re concerned that it’ll choose locations outside of Wits.
- Clare said she’d focus on getting the collectibles APIs done, and then we’ll push to production so that their team can use it.


<img alt="image" src="https://github.com/user-attachments/assets/3f67d987-34cb-4c63-98b1-58e7ce462b64" />

# 2 Sep
- Documentation for our external APIs was finalized and shared with both the Muscle Mommies team and the Girls’ Girls team.  

<img alt="image" src="https://github.com/user-attachments/assets/65f73f0c-034e-4326-b036-e96d41f8ddf0" />


- Note: Muscle Mommies has now decided to instead use our quest creation API. This is also available for their use.

[Muscle Mommies External API Doc](https://tino-ryan.github.io/Muscle-mommies/api_documentation/)

<img  alt="image" src="https://github.com/user-attachments/assets/51b994ec-6732-4e0d-a82a-4571aa4a9dcd" />

## 17 Sep
- Continued to communicate with the Muscle Mommies group to ensure that the API was functional for them.
<img  alt="image" src="https://github.com/user-attachments/assets/5d41cfc2-dc42-483a-b001-657dd9b3814b" />

# 20 Sep 
- Debugging session held jointly with their team to resolve integration issues.  
![WhatsApp Image 2025-09-29 at 21 53 18_e96c54b9](https://github.com/user-attachments/assets/3e1a73a4-ff91-430d-8a36-6f01ef93c13a)

## Our Implementation  
- On **20 September**, Girls’ Girls successfully integrated the **Muscle Mommies Thrift Stores API** into the **Wits Campus Quest Site**.  
The integration is now fully functional and supports real-time thrift store quests within our platform.  

<img  alt="image" src="https://github.com/user-attachments/assets/e3487798-94fd-487b-8a51-8dab60a2791c" />

- With a custom Badge
<img alt="image" src="https://github.com/user-attachments/assets/e9cc5004-bf5c-4597-908e-5aed5be1f2bb" />

# Sept 29
- On **29 September**, Girls’ Girls made the call, following advice from the stakeholder, to ensure the Muscle Mommies API only fetches stores on Wits Campus. We did this to ensure the safety of our users, as we cannot be sure of the safety of areas around campus. We also ensured that the API is called everytime the quests page is loaded, in case of new stores opening on campus.

## Their Implementation
![WhatsApp Image 2025-09-30 at 14 50 05_5c83017e](https://github.com/user-attachments/assets/ad3447c4-295d-4a64-bdfd-7aeb63ed63e9)
