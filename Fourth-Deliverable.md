<h1 align="center">Fourth Deliverable</h1>

# Contents Table
- [1. Project Requirements](#1-project-requirements)
- [2. Poster](#2-poster)
- [3. System Design](#3-system-design)
- [3.1 Logic View](#31-logic-view)
- [3.2 Data Model](#32-data-model)
- [3.3 Implementation View](#33-implementation-view)
- [3.4 Deployment View](#34-deployment-view)
- [4. Usability Analysis](#4-usability-analysis)
- [5. Future Work](#5-future-work)
- [6. Video](#6-video)

# 1. Project Requirements
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7f02b7ac-7fff-8338-6af1-f96f9cfd71e9"><br /><br /><div dir="ltr" style="margin-left:-41.25pt;" align="left">

Requirement identifier | Requitement | Developed
-- | -- | --
FR01 | The system shall provide the user with the ability to upload pictures to the system from their files, gallery or capture the picture directly. | YES
FR02 | If a user wants to virtually try on his clothes, then the system should be able to join a user's picture of themselves and their clothes. | YES
FR03 | When a user presses the button to save an uploaded garment, the system shall have the ability to store it in the user's closet after requesting the user for the garment's features. | YES
FR04 | In case a closet view is implemented, the system shall provide the user with the ability to view, use and delete their garments from the closet. | YES
FR05 | The system shall provide the user with the ability to create outfits with either stored or uploaded garments. | YES
FR06 | In case an outfit creation feature is included, the system shall provide the user with the ability to store or save outfits in their closet after requesting the user for the outfit's features. | YES
FR07 | While the user enables the feature, the system shall be capable of generating random outfits with the user's stored garments as daily recommendations. | NO
FR08 | The system shall allow the user to generate random outfits after pressing a button. | YES
FR09 | If a "generate random outfits" feature is implemented, the system could generate random outfits based on a user description or specification through natural language processing or a features form. | YES
FR10 | In case a closet view is implemented, the system shall allow the user to view and delete any outfit in their closet that they have previously selected. | YES
FR11 | In case a user hasn't registered in the system, the system shall provide the user with the ability to create an account. | YES
FR12 | If the user has an account, the system shall provide the user with the ability to access their own account. No one must be able to access other users' accounts. | YES
FR13 | If a calendar section is included, the system should provide the user with the ability to schedule an outfit for specific days of the week. | NO
FR14 | The system could grant the user the ability to make their outfits public or private at the moment they are saving a recommended outfit or creating a new outfit. | NO
FR15 | If the ability to make an outfit public or private is implemented, the system could grant users the ability to explore and view other users' public outfits. | NO
FR16 | In case the deadline for an outfit comes, the system could notify the user with the scheduled outfit for today through email, text messages, or cellphone notifications. | NO
FR17 | In case the "explore users' public outfits" feature is implemented, the system could provide users with the ability to save or remove those outfits from their closet. | NO
FR18 | If the user wants to save time searching for a certain garment or outfit, the system shall provide users with the ability to search garments and outfits by words that are supposed to be in the product name or description. | YES
FR19 | The system shall provide users with the ability to categorize garments and outfits into custom-defined categories (e.g., casual, formal, summer, winter, etc). | YES
FR20 | The system should provide a recommendation feedback mechanism, allowing users to provide feedback on the accuracy and relevance of the outfit recommendations. | NO
FR21 | The system shall support multiple languages to cater to a diverse user base. | NO
FR22 | The system should have a user-friendly onboarding process to guide new users through the functionalities and features of the application. | YES
FR23 | The system will have a different Home if the user is already registered and logs in. | YES
FR24 | The system should provide the user with the ability to see and modify its own profile information and data. | YES
FR25 | The system should be able to create a description for each garment. | YES

</div></b><!--EndFragment-->

</body>
</html>

# 2. Poster

<p align="center"><img align="center" alt="Poster" src="./Images/Poster.jpeg"></img></p>

# 3. System Design
## 3.1 Logic View

<p align="center"><img align="center" alt="Data Models" src="./Images/Diagrama de Clases.png"></img></p>

## 3.2 Data Model

<p align="center"><img align="center" alt="Data Models" src="./Images/DataBase Models.png"></img></p>

## 3.3 Implementation View
![Captura de pantalla (151)](https://github.com/JuanFelipeRestrepoBuitrago/DressYourself/assets/104210520/3205e399-c916-4df2-8a75-d733d2202097)

## 3.4 Deployment 


<p align="center"><a href="https://miro.com/app/board/uXjVMp1FiHc=/?share_link_id=727724497090"><img align="center" alt="Data Models" src="./Images/Deployment Diagram.jpg"></img></a></p>

# 4. Usability Analysis
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-496c025b-7fff-24c8-22a3-097429e038aa"><div dir="ltr" style="margin-left:0pt;" align="left">

Comment / Observation | Possible improvement action | Improvement implementation (Yes / No)
-- | -- | --
In Learn More: When you press this button it doesn't take you anywhere. | We can make that when someone press this button give a brief description of what the page is about. | No
For convenience it would be good to add the function of slide the outfits | In the view of the outfits, use a rail that allows sliding of the images. | Yes
Change Outfits name to Closet since it's a bit confusing | In the navigation bar, modify the name from outfits to closet so that it is more understandable. | Yes
Allow not all fields to be mandatory in add outfits. | Modify the form and allow blank fields for add outfits. | Yes
When uploading images, allow you to slide the images. | We can use a CSS function to allow sliding images for uploading images. | No

</div></b><!--EndFragment-->

</body>
</html>

# 5. Future Work
The first and most important feature we could upgrade in DressYourself is the images joining process. Currently, we are using a library to merge images using an the original image and a mask image; however, the result is not perfect. We could enhance this aspect by implementing a machine learning algorithm for images merging. This algorithm could be trained with a large dataset of images and learn how to join them in a more optimal manner without need of a mask image. 

Another potential upgrade for the future is not an application's functional requirement, but the way of navigation. Currently, there is just a navbar and it's not as pretty as we would want. The idea is to implement a more intuitive and prettier navigation system.

Taking requirements and features we don't implement, the most relevant feature or section to work in is the outfits social media. This consists that every user could set an outfit as private or public so other users can view this outfit and even save it.
# 6. Video
> [Link](https://youtu.be/9lj_aTBI4j0)
