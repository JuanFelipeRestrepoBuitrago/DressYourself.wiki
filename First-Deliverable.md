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

# 3. Specific Requirements

## 3.1 External Interfaces
Our system might require using an external interface if we don't have the resources to run or the ability to develop AI models in our project. The external interface name is Stable Diffusion. We are planning to use this external interface to join pictures of people with clothes pictures in order to see people virtually trying on clothes. Stable Diffusion is an app which allows to generate images from text; nevertheless, ControlNet is a Stable Diffusion feature which allows to insert an image as a parameter to generate the new image. 

We expect to have a success rate of 70% because is a very current and modern technology. We want to use it as an API, and we expect to send and receive images through it. 
## 3.2 Functions
### FR01
The system shall provide the user with the ability to upload pictures to the system from their files, gallery or capture the picture directly. 
### FR02
If a user wants to virtually try on his clothes, then the system should be able to join a user's picture of themselves and their clothes.
### FR03
When a user presses the button to save an uploaded garment, the system shall have the ability to store it in the user's closet after requesting the user for the garment's features.
### FR04
In case a closet view is implemented, the system shall provide the user with the ability to view, use and delete their garments from the closet. 
### FR05
The system shall provide the user with the ability to create outfits with either stored or uploaded garments.
### FR06
In case an outfit creation feature is included, the system shall provide the user with the ability to store or save outfits in their closet after requesting the user for the outfit's features.
### FR07
While the user enables the feature, the system shall be capable of generating random outfits with the user's stored garments as daily recommendations.
### FR08
If a "generate random outfits" feature is included, then the system shall allow the user to generate random outfits after pressing a button.
### FR09
If a "generate random outfits" feature is implemented, the system could generate random outfits based on a user description or specification through natural language processing or a features form.
### FR10
In case a closet view is implemented, the system shall allow the user to view and delete any outfit in their closet that they have previously selected.
### FR11
In case a user hasn't register in the system, the system shall provide the user with the ability to create an account.
### FR12
If the user has an account, the system shall provide the user with the ability to access their own account. No one must be able to access other users' account.
### FR13
If a calendar section is included, the system should provide the user with the ability to schedule an outfit for specific days of the week. 
### FR14
The system could grant the user the ability to make their outfits public or private at the moment they are saving a recommended outfit or create a new outfit. 
### FR15
If the ability to make an outfit public or private is implemented, the system could grant users the ability to explore and view other users' public outfits.
### FR16
In case the deadline for an outfit comes, the system could notify the user with the scheduled outfit for today through email, text messages or cellphone notifications.
### FR17
In case the "explore users' public outfits" feature is implemented, the system could provide users with the ability to save or remove those outfits from their closet.

