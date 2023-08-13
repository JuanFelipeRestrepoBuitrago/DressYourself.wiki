<h1 align="center">First Deliverable</h1>

# Contents Table
- [1. Introduction](#1-introduction)
- [1.1 Purpose](#11-purpose)
- [1.2 Scope](#12-scope)
- [1.3 Product Overview](#13-product-overview)
- [1.3.1 Product Prospective](#131-product-prospective)
- [1.3.2 Product Functions](#132-product-functions)
- [1.3.3 User Characteristics](#133-user-characteristics)
- [1.3.4 Limitations](#134-limitations)
- [1.4 Definitions](#14-definitions)
- [2. References](#2-references)
- [3. Specific Requirements](#3-specific-requirements)
- [3.1 External Interfaces](#31-external-interfaces)
- [3.2 Functions](#32-functions)
- [3.3 Usability Requirements](#33-usability-requirements)
- [3.4 Performance Requirements](#34-performance-requirements)
- [3.5 Logical Database Requirements](#35-logical-database-requirements)
- [3.6 Design Constraints](#36-design-contraints)
- [4. Video](#4-video)


# 1. Introduction
## 1.1 Purpose
- We will create a web app that simulates an online closet and let the user try his clothes.  This arises from the need to try on clothes in a matter of minutes without really having to stand in front of the closet thinking about what outfit suits me and how to combine it with other clothes. The principal purpose is to simulate a virtual environment of a closet that allows the user to try any outfit he wants in a couple of minutes. This should be really accurate of how the user will look in real life with the clothes on
## 1.2 Scope
- This application will be called DressYourSelf, it will be easy to use for any user. The user will enter from his device through a browser and will login the platform registering his data. Later he will have the possibility to simulate a virtual closet by using a photo of himself and the clothes he wants to try on. This will not only save the user time but will also allow them to try outfits without being in front of their closet in a very fun and innovative way. 
## 1.3 Product Overview
- Going into more detail, our framework will be Django and we will rely on Python to achieve certain specific operations. HTML will be a crucial part of our project since it will allow us an easy creation of our website. We will also rely on an AI called ControlaNet and specialized StableDifussion to modify photos in a very precise way.
## 1.3.1 Product Prospective
-
## 1.3.2 Product Functions
-
## 1.3.3 User Characteristics
- The main group we want to reach is young people. These are characterized by having extensive knowledge in the use of technology which would not limit us so much in the complexity of the platform, in the same way its design will be very intuitive which will allow people beyond the desired group to interact with our product.
## 1.3.4 Limitations
- At first, our main limitation is how to implement AI and that our computers do support its use correctly. It will also be a challenge to be able to connect the AI with the platform to be able to edit the images.
## 1.4 Definitions

# 2. References
-

# 3. Specific Requirements

## 3.1 External Interfaces
Our system or service doesn't require or use external interfaces. We plan to include Diffusion Models inside our project, not as an external interface or API. 
## 3.2 Functions
**FR01:** The system shall provide the user with the ability to upload pictures to the system from their files, gallery or capture the picture directly. 

**FR02:** If a user wants to virtually try on his clothes, then the system should be able to join a user's picture of themselves and their clothes.

**FR03:** When a user presses the button to save an uploaded garment, the system shall have the ability to store it in the user's closet after requesting the user for the garment's features.

**FR04:** In case a closet view is implemented, the system shall provide the user with the ability to view, use and delete their garments from the closet. 

**FR05:** The system shall provide the user with the ability to create outfits with either stored or uploaded garments.

**FR06:** In case an outfit creation feature is included, the system shall provide the user with the ability to store or save outfits in their closet after requesting the user for the outfit's features.

**FR07:** While the user enables the feature, the system shall be capable of generating random outfits with the user's stored garments as daily recommendations.

**FR08:** If a "generate random outfits" feature is included, then the system shall allow the user to generate random outfits after pressing a button.

**FR09:** If a "generate random outfits" feature is implemented, the system could generate random outfits based on a user description or specification through natural language processing or a features form.

**FR10:** In case a closet view is implemented, the system shall allow the user to view and delete any outfit in their closet that they have previously selected.

**FR11:** In case a user hasn't registered in the system, the system shall provide the user with the ability to create an account.

**FR12:** If the user has an account, the system shall provide the user with the ability to access their own account. No one must be able to access other users' accounts.

**FR13:** If a calendar section is included, the system should provide the user with the ability to schedule an outfit for specific days of the week. 

**FR14:** The system could grant the user the ability to make their outfits public or private at the moment they are saving a recommended outfit or creating a new outfit. 

**FR15:** If the ability to make an outfit public or private is implemented, the system could grant users the ability to explore and view other users' public outfits.

**FR16:** In case the deadline for an outfit comes, the system could notify the user with the scheduled outfit for today through email, text messages, or cellphone notifications.

**FR17:** In case the "explore users' public outfits" feature is implemented, the system could provide users with the ability to save or remove those outfits from their closet.

**FR18:** If the user wants to save time searching for a certain garment or outfit, the system shall provide users with the ability to search garments and outfits by words that are supposed to be in the product name or description.

**FR19:** The system shall provide users with the ability to categorize garments and outfits into custom-defined categories (e.g., casual, formal, summer, winter, etc).

**FR20:**  The system should provide a recommendation feedback mechanism, allowing users to provide feedback on the accuracy and relevance of the outfit recommendations.

**FR21:** The system shall support multiple languages to cater to a diverse user base.

**FR22:** The system should have a user-friendly onboarding process to guide new users through the functionalities and features of the application.


## 3.3 Usability Requirements
**UR01:** The user interface shall provide the users with the ability to interact with themselves easily.

**UR02:** The system shall grant blind people the ability to use the application including accessibility methods such as page voice reading or a voice guide that asks the user what to do.

**UR03:** While generating the merged image with all the clothes on, the system shall guarantee users a maximum of 10 seconds of waiting.

**UR04:** While accessing and loading the application website, the system shall load the page in less than 2 seconds. 

**UR05:** The user interface shall guarantee to have a beautiful and uncomplicated design. It shall be pleasant to see it.

**UR06:** If the application is accessible through a website, the system should ensure responsive design for optimal user experience across different devices and screen sizes.

## 3.4 Performance Requirements
**PR01:** The system shall have the ability to support one hundred simultaneous users running the application.  

**PR02:** The system should allow fifty database transactions per second and twenty-five simultaneous database transactions for both normal and peak workload conditions. 

**PR03:** The system shall handle a variety of information about clothes as: image, description, name, and category and for each user the system shall be able to store a maximum of one thousand articles between clothes and outfits.

**PR04:** The system shall guarantee users personal data security preventing data hacking and other users' invasion of personal information without the consent of the current user.

**PR05:** The system could guarantee its usage with a minimum network speed of fifteen Mbps.

## 3.5 Logical Database Requirements
**LDR01:** The database should store user profiles containing personal information and clothing preferences. It should allow users to update their preferences and information as needed.

**LDR02:** The database should store information about individual garments, including images, descriptions, categories, and associated metadata. It should also store data about created outfits, including the garments used and user-specific customization.

**LDR03:** The database should establish a relationship between users and the garments and outfits in their closets, allowing users to easily retrieve, modify, and delete items in their collection.

**LDR04:** The database should store user feedback and interactions with recommended outfits, including ratings, reviews, and any adjustments users make to the suggested outfits.

**LDR05:** The database should maintain a log of user interactions, including outfit selections, modifications, deletions, and searches. This history will help personalize recommendations and provide insights into user behavior.

## 3.6 Design Constraints
**DC01:** The application's design and development must adhere to the compatibility constraints of Django and MySQL. This includes selecting libraries, frameworks, and tools that are well-supported and compatible with both platforms.

**DC02:** The design should take into account the scalability constraints of both Django and MySQL to ensure that the application can handle increasing user loads and data volume. Proper caching mechanisms, load balancing, and asynchronous processing should be considered.

**DC03:** Design should account for variations in browser rendering and behavior. Testing and optimizing the app to run smoothly on popular web browsers (eg Chrome, Firefox, Safari, Edge) to provide a consistent experience for all users.

**DC04:** Optimizing the frontend (HTML, CSS, JavaScript) for performance by minimizing page load times, compressing and minifying files, using browser caching.

**DC05:** Design a mechanism for users to provide feedback on the quality and relevance of AI-generated recommendations. Incorporate user feedback into the model's learning process to improve the accuracy of future suggestions.

# 4. Video
-
