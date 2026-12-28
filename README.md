# men-project-planning
# MEN Project Kickoff: Idea & Data Brainstorming

## Project Name: ReLife

*Give your items a second life.*

---

## 1. Brainstorm Project Ideas

- **Idea 1:** ReLife – A platform for selling and donating unused items.
- **Idea 2:** FindIt – A lost and found platform that helps people recover their missing belongings.
- **Idea 3:** BorrowBox – A platform where users can lend and borrow items from other users.

---

## 2. Choose a Project

**What is your application about?**

ReLife is a platform where users can sell or donate items they no longer need, such as clothes, books, furniture, accessories and electronics.

Users can browse available items, post their own items, save their favorites and send requests to purchase or receive items from other users.

**Who would use your application?**

Anyone who wants to sell or donate unused items, or find second-hand items at affordable prices or for free. The application can be useful for students, families and the local community in Bahrain.

**What problem does your application solve, or what does it help users accomplish?**

Many people have items in good condition that they no longer use. At the same time, other people may need these items but cannot afford to buy them at their original prices.

ReLife provides a central platform for selling and donating these items. It encourages reuse, reduces waste and helps people find affordable or free items.

**What are three things users should be able to do in your application?**

- Create and manage their own items for sale or donation.
- Browse available items and save their favorites.
- Send item requests and accept or reject received requests.

---

## 3. Brainstorm Your Data

### Your First Additional Schema

**Schema Name: Item**

**What details do you need to store?**

- name — String
- description — String
- category — String
- condition — String
- offerType — String
- price — Number
- imageUrl — String
- area — String
- availability — String
- postedBy — ObjectId (reference to a User)
- savedBy — Array of ObjectIds (references to Users)

**Fields with limited choices:**

- category — Clothes, Books, Furniture, Electronics, Accessories, Other
- condition — New, Like New, Good, Fair
- offerType — Sale, Donation
- availability — Available, Reserved, Sold, Donated

The price will be zero if the item is offered for donation.

### Your Second Additional Schema

**Schema Name: ItemRequest**

**What details do you need to store?**

- item — ObjectId (reference to an Item)
- requestedBy — ObjectId (reference to a User)
- message — String
- requestStatus — String
- createdAt — Date

**Fields with limited choices:**

- requestStatus — Pending, Accepted, Rejected

The ItemRequest schema will be a separate schema that allows users to send requests and track their status. Item owners can view, accept or reject requests for their items.

---

## 4. Think About Your User Schema

**What additional information, if any, would you like to store about your users?**

NONE.

I think the existing username and password fields are enough for the first version of ReLife.

In the future, I might add a display name, profile picture or contact information.

### User Roles (Optional)

**Would your application benefit from different user roles?**

No. Every registered user can sell items, donate items or request items from other users.

**If yes, what would those roles be, and what could each role do?**

Not applicable.

Users do not need separate buyer, seller or donor roles because they can perform these actions using the same account.

However, only the owner of an item can edit or delete it and manage its received requests.

---

## 5. Think About Relationships

**Which of your schemas will be related to the User schema?**

Both Item and ItemRequest.

**Describe the relationships in sentences.**

- Each item belongs to the user who posted it.
- A user can post zero or many items.
- A user can save zero or many items, and an item can be saved by zero or many users.
- Each item request belongs to the user who submitted it.
- A user can submit zero or many item requests.
- Each item request is associated with one item.
- An item can receive zero or many requests.

### Relationships

| Schema 1 | Relationship | Schema 2 | Type |
| --- | --- | --- | --- |
| User | posts | Item | One-to-Many |
| User | saves | Item | Many-to-Many |
| User | sends | ItemRequest | One-to-Many |
| Item | receives | ItemRequest | One-to-Many |

---

## 6. Think About Functionality and Permissions

**Which model will have full CRUD functionality?**

Item.

- **Create:** Users can post new items for sale or donation.
- **Read:** Users and visitors can browse items and view their details.
- **Update:** Item owners can edit their items and update their availability.
- **Delete:** Item owners can delete their items.

The ItemRequest model will allow users to create requests, view their submitted requests and allow item owners to update the status of received requests.

**What actions should require a user to be signed in?**

- Posting new items.
- Editing their own items.
- Deleting their own items.
- Sending requests for items posted by other users.
- Viewing their submitted requests.
- Viewing received requests for their own items.
- Accepting or rejecting received requests.
- Adding or removing favorite items.
- Viewing their personal favorites.
- Viewing and managing their own items.
- Updating the availability of their own items.

Visitors should be able to browse available items and view item details without signing in.

Only item owners should be able to edit or delete their items and manage the requests they receive.

---

## 7. Choose a Visual Theme

**Which style would suit your application?**

Minimal, modern, clean and welcoming.

I want the website to be easy to navigate, with item images as the main focus. The design should reflect sustainability and encourage people to reuse items instead of throwing them away.

**What colors would you like to use?**

- Dark green
- Cream
- White
- Dark charcoal

**Are there any websites or applications that inspire you?**


---

## 8. Explore Stretch Goals

**Are there any additional features or APIs you would be interested in exploring?**

- Search functionality to help users find specific items.
- Filters based on category, price, condition and area.
- Image upload functionality using an image hosting service.
- A personal dashboard showing the user's activity.
- Statistics showing how many items a user has sold or donated.
- A rating and review system for users.

**How would these features benefit your application's users?**

Search and filters would make it easier for users to find suitable items.

Image upload functionality would make posting items more convenient.

A personal dashboard would help users manage their items, favorites and requests in one place.

Statistics would encourage users to continue selling and donating unused items, while ratings and reviews could help build trust between users.

---

## 9. Start Thinking About User Stories

1. As a signed-in user, I want to post an item for sale or donation so that someone else can benefit from it.

2. As a signed-in user, I want to send a request for an item so that I can purchase or receive something I need.

3. As an item owner, I want to accept or reject received requests so that I can decide who receives my item.
