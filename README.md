# MEN Project Kickoff: Idea & Data Brainstorming

## Introduction

It's almost time to build your own full-stack application!

Before we start coding, let's spend some time thinking about what we want to build, who will use it, and what information our application needs to store.

This is a brainstorming exercise. Your answers do not need to be perfect, and you can change your mind during our project planning session.

## Project Requirements

Your application must:

- Use the MEN stack (MongoDB, Express and Node.js) with EJS.
- Start with our `men-auth-template`.
- Include a total of three schemas, including the existing User schema. One of your additional schemas may be embedded.
- Have a relationship between at least one of your additional schemas and the User schema.
- Include full CRUD functionality for at least one of your additional models.
- Perform at least one meaningful database operation involving your other schema. If it is embedded, you can save or read it through its parent model.
- Use the `isSignedIn` middleware to protect routes that require authentication.
- Have a styled, consistent visual theme.

You do not need to write any application code for this exercise.

## 1. Brainstorm Project Ideas

Think about your interests, hobbies, everyday problems, or applications that could be useful to a business or community.

Here are some ideas to get you started, along with examples of information you might store:

- **Job Application Tracker:** Applications and interviews
- **Study Planner:** Courses and study sessions
- **Restaurant Discovery:** Restaurants and reviews
- **Community Events Platform:** Events and registrations
- **Recipe Sharing Platform:** Recipes and ingredients
- **Book Club Platform:** Books and discussions
- **Maintenance Request Portal:** Maintenance requests and comments
- **Travel Planner:** Trips and destinations
- **Freelance Project Manager:** Projects and tasks
- **Fitness Tracker:** Workouts and exercises
- **Small Business Inventory System:** Products and stock movements

Remember that every idea will also include the existing User schema.

Come up with three potential project ideas:

- Idea 1:Community Events Platform: Events and registrations
- Idea 2:Book Club Platform: Books and discussions
- Idea 3:Restaurant Discovery: Restaurants and reviews

## 2. Choose a Project

**What is your application about?**
Event organizers, volunteers, and community members intrested in participating in local events.  
**Who would use your application?**
event organizers, people looking to volunteer and contribute in the community. 

**What problem does your application solve, or what does it help users accomplish?**
The platform provides a central place where organizers can share community events and users can discover volunteering opportunities, register to participate, and communicate with organizers.

**What are three things users should be able to do in your application?**

- Create, edit and manage community events. 
- Browse upcoming events and apply to volunteer. 
- Ask questions and communicate with event organizers through comments. 

## 3. Brainstorm Your Data

Think about what your application needs to remember, even after a user closes their browser or signs out.

For example, a maintenance request application might need to remember:

- The name of the event
- A description of the event
- The location
- The date 
- The user can apply to volunteer 
- The user how applied
- The list of applicants
- The list of the events 

Eventually, these pieces of information will become fields in our database schemas.

### Choosing Data Types

As you brainstorm, consider what type of information each field will store.

- Name: String
- Email: String
- contact: String
- Password: String
- Event: String
- Event status: String
- Description: String
- Date: Date
- Organizer: ObjectId (User)
- Comments content: String
- Comment author: String
- Volunteers contact: Number
- Volunteers Name: String 
  

### What about information with limited choices?

Sometimes we want a field to accept only certain values.

For example, a maintenance request might have a status of:

- Upcoming 
- Ongoing
- Completed 

Mongoose allows us to limit the accepted values of a String or Number field using something called `enum`.

You don't need to know how to write an `enum` yet. Just consider whether any of your fields should have a limited set of possible values.

### Your First Additional Schema

**What details do you need to store?**

Write each detail alongside its expected data type.

For example:

- title — String
- price — Number
- isAvailable — Boolean

Your fields:

- title — String 
- description — string
- date — Date
- organizer — ObjectId (User) 
- applicants — Array of ObjectId (User)
- status — String( Enum: Upcoming, Ongoing, Completed)



### Your Second Additional Schema

**What details do you need to store?**

- comments — Array of embedded Comment objects 
- author — ObjectId(User) 

## 4. Think About Your User Schema 

Our MEN Auth Template already provides a User schema that allows users to create accounts and sign in.

However, you are allowed to add additional fields to this schema to meet the needs of your application!

For example:

- An event name
- A display name
- A contact number 
- An email 
- A list of applied events 
- A list of events 


Keep the existing username and password fields, but feel free to add more!

**What additional information, if any, would you like to store about your users? (Put NONE if you don't want to change the User schema at all)**

-

### User Roles (Optional)

Not every user necessarily needs to have the same permissions.

For example:

- **User:** Can create, browse, apply and comment.



You are not required to implement multiple roles. Many applications work perfectly well with just one type of user.

**Would your application benefit from different user roles?**


**If yes, what would those roles be, and what could each role do?**


## 5. Think About Relationships

Think back to our Open House application.

Each listing had an `owner`, and each question had an `author`.

These relationships allowed us to identify which user a particular piece of data belonged to.

Your application must also have at least one relationship between an additional schema and the User schema.

**Which of your schemas will be related to the User schema?**
User schema — one to many 
Event schema — one to many 
Comment schema — many to many 

**Describe the relationship in a sentence.**

Each event belongs to the user who submitted it.
Each comment belong to the user who submitted it. 
Each user can apply to one or more event.
Each user can comment to one or more event.


## 6. Think About Functionality and Permissions

Your application must have full CRUD functionality for at least one of your additional models:

- **Create:** Add new event.
- **Read:** View existing events.
- **Update:** Change existing event.
- **Delete:** Remove existing event.

**Which model will have full CRUD functionality?**
Events

**What actions should require a user to be signed in?**
creating event, applying and commenting. 


## 7. Choose a Visual Theme

Your application should have a consistent appearance.

Start thinking about how you would like your application to look and feel.

For example:

- Minimal and modern
- Elegant and sophisticated
- Bright and playful
- Warm and welcoming
- Professional and corporate
- Dark and futuristic

**Which style would suit your application?**
warm and welcoming

**What colors would you like to use?**
green gold and white

**Are there any websites or applications that inspire you?**
no 

You do not need to create a wireframe or choose exact colors yet.

## 8. Explore Stretch Goals

A stretch goal is an optional feature that you can work on after your application's essential features are complete.

One way to add interesting functionality to your application is by using an external API.

An external API allows your application to request information or functionality from another service.

For example, instead of building your own mapping software, your application could use a maps API to display locations.

Some ideas include:

- **Maps:** Display event locations or nearby places.
- **Artificial Intelligence:** Add an AI assistant or recommendation feature.
- **Recipes and Nutrition:** Search recipes or retrieve food information.
- **Weather:** Display weather forecasts.
- **Books:** Retrieve book information and covers.
- **Currency Conversion:** Convert prices between currencies.
- **Image Upload:** Use a file upload or image hosting service to allow users to upload their own images.

You don't need to know how these services work yet. Keep in mind that some public APIs require an account, an API key or payment.

**Are there any additional features or APIs you would be interested in exploring?**

- **Maps:** Display event locations on a map to help users to find events and get directions.
- **Image Upload:** Allow event organizors to upload images or posters for their events to make them more attractive and informative.

**How would these features benefit your application's users?**

- Maps API: Helps users easily find event locations, get directions, and plan how to reach the event.
- Image Upload: Allows organizers to share event posters and images, making events more attractive and helping users better understand what the event is about.


## 9. Start Thinking About User Stories

A user story describes something a user wants to accomplish.

We normally write user stories using this format:

As a [type of user], I want to [perform an action], so that [reason].

For example:

- As a resident, I want to submit a maintenance request so that I can report a problem in my apartment.
- As a resident, I want to view my previous requests so that I can check their status.
- As a maintenance employee, I want to update the status of a request so that the resident knows when the problem has been resolved.

Write three possible user stories for your application.

If you are considering multiple user roles, remember to think about each type of user.


1. As an event organizer, I want to create and manage events so that I can share volunteering opportunities with the community.
2. As a user, I want to browse upcoming events so that I can find opportunities to volunteer and contribute to my community.
3. As a volunteer, I want to apply for an event so that I can participate and help the community.
4. As a user, I want to ask questions about an event so that I can get more information before registering.
5. As an event organizer, I want to view the list of applicants so that I can manage volunteers for my event.

