# Overview

This feature adds a blog/feed system that allows farmers and researchers to communicate with each other through posts.

Both types of users can:

* create posts

* like posts

* comment under posts

* view the profile of the person who wrote a post or comment

The idea behind this feature is to allow knowledge sharing between farmers and researchers. For example, farmers can ask questions or share issues from the field, and researchers can respond with advice or research insights.

## What Users Can Do

Users can:

* Create posts

* View the posts feed

* Like and unlike posts

* Comment under posts

* See whether a post was written by a farmer or researcher

* Click on the author's name to view their profile

Posts are also sorted by popularity, meaning posts with more likes appear first, if number of likes is equal between two posts than they are sorted by newest post first.

## Backend Structure

The blog system follows the same structure as the rest of the backend.

The code is separated into different layers to keep things organised:

models → database tables (Post, PostLike, PostComment)

schemas → request and response validation

repositories → database queries

services → creating posts, likes, comments

routers → API endpoints

## Creating a Post
**Endpoint**

POST /posts

**What It Does**

This endpoint allows **logged-in** user to create a post.

Steps performed:

* Reads the JWT token to identify the user

* Gets the user's id and role

* Saves the post in the database

* Returns the post with additional information (likes, comments, author name)

**Example Request**
```json
{
  "title": "sensors in dry soil",
  "content": "has anyone tried using moisture sensors in dry soil conditions?"
}
```
## viewing the Posts Feed
**Endpoint**

GET /posts

**What It Does**

This endpoint returns the full posts feed.

For each post it returns:

* title

* content

* author name

* author role (farmer or researcher)

* number of likes

* number of comments

* creation time

Posts are sorted by:

* number of likes

* newest posts

This helps highlight more useful or popular posts, as well as most recent posts.

## Liking a Post
**Endpoint**

POST /posts/{post_id}/like

**What It Does**

Allows a **logged-in** user to like a post.

**Steps performed:**

* verifies the user from the JWT token

* checks that the post exists

* checks the user has not already liked the post

* saves the like in the database

* returns the updated number of likes

**Example Response**
```json
{
  "message": "Post liked successfully",
  "likes_count": 5
}
```

## Removing a Like
**Endpoint**

DELETE /posts/{post_id}/like

**What It Does**

Allows a user to remove their like from a post.

Steps performed:

* verifies the user

* checks that the user previously liked the post

* removes the like

* returns the updated likes count

## Adding a Comment
**Endpoint**

POST /posts/{post_id}/comments

**What It Does**

Allows a **logged-in** user to comment under a post.

**Steps performed:**

* verifies the user using the JWT token

* checks that the post exists

* saves the comment in the database

* returns the created comment

**Example Request**
```json
{
  "content": "I have tried sensors in dry soil and they worked well"
}
```
## Viewing Comments
**Endpoint**

GET /posts/{post_id}/comments

**What It Does**

Returns all comments under a specific post.

Each comment includes:

* author name

* author role

* comment text

* creation time
## Viewing User Profiles

Users can click on the author's name to view their profile.

**Endpoint**

GET /profiles/{role}/{user_id}

**Example:**
```json
GET /profiles/farmer/1

{
  "id": 1,
  "role": "farmer",
  "full_name": "Thabo Mokoena",
  "email": "thabo@example.com"
}
```
this allows the frontend to open a profile page when clicking on the post author user name.

## Testing the Blog System

A simple demo page was created to make testing easier during development.

Open

http://127.0.0.1:8000/demo

From this page you can:

* log in

* create posts

* like posts

* add comments

* view user profiles

This page is only meant for development/testing and will likely be removed once the real frontend is implemented

## Possible Frontend Improvements

Some ideas that could improve the user experience:

Use different colors depending on user role

Example:

* green background → farmer posts

* blue background → researcher posts

This could make it easier to quickly see who is posting.

Another idea is to add a filter for the feed, so users can choose to see:

 * only farmer posts

 * only researcher posts

 * all posts