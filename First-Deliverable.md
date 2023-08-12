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

# 1. Introduction
## 1.1 Purpose
- We will create a web app that simulates an online closet and let the user try his clothes.  This arises from the need to try on clothes in a matter of minutes without really having to stand in front of the closet thinking about what outfit suits me and how to combine it with other clothes. The principal purpose is to simulate a virtual environment of a closet that allows the user to try any outfit he wants in a couple of minutes. This should be really accurate of how the user will look in real life with the clothes on
## 1.2 Scope
- This application will be called DressYourSelf, it will be easy to use for any user. The user will enter from his device through a browser and will login the platform registering his data. Later he will have the possibility to simulate a virtual closet by using a photo of himself and the clothes he wants to try on. This will not only save the user time but will also allow them to try outfits without being in front of their closet in a very fun and innovative way. 
## 1.3 Product Overview
- Going into more detail, our framework will be Django and we will rely on Python to achieve certain specific operations. HTML will be a crucial part of our project since it will allow us an easy creation of our website. We will also rely on an AI called ControlaNet and specialized StableDifussion to modify photos in a very precise way.
## 1.3.1 Product Prospective
## 1.3.2 Product Functions
## 1.3.3 User Characteristics
- The main group we want to reach is young people. These are characterized by having extensive knowledge in the use of technology which would not limit us so much in the complexity of the platform, in the same way its design will be very intuitive which will allow people beyond the desired group to interact with our product.
## 1.3.4 Limitations
- At first, our main limitation is how to implement AI and that our computers do support its use correctly. It will also be a challenge to be able to connect the AI with the platform to be able to edit the images.
## 1.4 Definitions


# 3. Specific Requirements

## 3.1 External Interfaces
Our system or service doesn't require or use external interfaces. We are planning to include Diffusion Models inside our project, not as an external interface or API. 
## 3.2 Functions
**FR01:** the system shall provide the user with the ability to upload pictures to the system from their files, gallery or capture the picture directly. 

**FR02:** if a user wants to virtually try on his clothes, then the system should be able to join a user's picture of themselves and their clothes.

**FR03:** when a user presses the button to save an uploaded garment, the system shall have the ability to store it in the user's closet after requesting the user for the garment's features.

**FR04:** in case a closet view is implemented, the system shall provide the user with the ability to view, use and delete their garments from the closet. 

**FR05:** the system shall provide the user with the ability to create outfits with either stored or uploaded garments.

**FR06:** in case an outfit creation feature is included, the system shall provide the user with the ability to store or save outfits in their closet after requesting the user for the outfit's features.

**FR07:** while the user enables the feature, the system shall be capable of generating random outfits with the user's stored garments as daily recommendations.

**FR08:** if a "generate random outfits" feature is included, then the system shall allow the user to generate random outfits after pressing a button.

**FR09:** if a "generate random outfits" feature is implemented, the system could generate random outfits based on a user description or specification through natural language processing or a features form.

**FR10:** in case a closet view is implemented, the system shall allow the user to view and delete any outfit in their closet that they have previously selected.

**FR11:** in case a user hasn't register in the system, the system shall provide the user with the ability to create an account.

**FR12:** if the user has an account, the system shall provide the user with the ability to access their own account. No one must be able to access other users' account.

**FR13:** if a calendar section is included, the system should provide the user with the ability to schedule an outfit for specific days of the week. 

**FR14:** the system could grant the user the ability to make their outfits public or private at the moment they are saving a recommended outfit or create a new outfit. 

**FR15:** if the ability to make an outfit public or private is implemented, the system could grant users the ability to explore and view other users' public outfits.

**FR16:** in case the deadline for an outfit comes, the system could notify the user with the scheduled outfit for today through email, text messages or cellphone notifications.

**FR17:** in case the "explore users' public outfits" feature is implemented, the system could provide users with the ability to save or remove those outfits from their closet.

**FR18:** if the user wants to save time searching for a certain garment or outfit, the system shall provide users with the ability to search garments and outfits by words which are supposed to be in the product name or description.

**FR19:** 

**FR20:** 
## 3.3 Usability Requirements
**UR01:** the user interface shall provide the users with the ability to easily interact with itself.

**UR02:** the system shall grant blind people the ability to use the application including accessibility methods as page voice reading or a voice guide which asks the user what to do.

**UR03:** while generating the merged image with all the clothes on, the system shall guarantee users a maximum of 10 seconds waiting.

**UR04:** while accessing and loading the application website, the system shall load the page in less than 2 seconds. 

**UR05:** the user interface shall guarantee to have a beautiful and uncomplicated design. It shall be pleasant to see it.
## 3.4 Performance Requirements

