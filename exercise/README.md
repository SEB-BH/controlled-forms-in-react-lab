<h1>
  <span class="headline">React Forms Lab</span>
  <span class="subhead">Exercise</span>
</h1>

## Introduction

In this lab, you will build a form that lets a user add books to a list.

You will use state to:

* Store the books
* Store the form input values
* Update the form as the user types
* Add a new book when the form is submitted

## What you'll build

Your app will include:

* A title input
* An author input
* An **Add Book** button
* A list of the books the user has added

![Solution UI](../assets/solution-ui.png)

Complete all of your work inside `src/components/Form.jsx`.

## Lab exercises

### 1. Create the books state

Create a state variable named `books`. It should begin as an empty array.
Each book added to this array will be an **object** with a `title` and an `author`.

### 2. Create the form state

Create a state variable named `formData`. It should begin as an object with an empty `title` and `author`.

### 3. Scaffold `handleChange` and `handleSubmit`

Scaffold these functions. Each should accept an event object as an argument. For now, these functions can remain empty.

### 4. Create the form

Create a form with inputs for the book's title and author.
Each input should include:

* A `name` that matches a property in `formData`
* A `value` connected to `formData`
* An `onChange` connected to `handleChange`

Add a submit button and ensure that your form uses the `handleSubmit` function when submitting.

### 5. Finish `handleChange`

This function should run whenever the user types in an input.

Inside the function:

1. Copy the current `formData` object.
2. Use the input's `name` to choose which property to update.
3. Use the input's `value` as the new value.
4. Update `formData` using `setFormData`.


### 6. Finish `handleSubmit`

1. Prevent the page from refreshing.
2. Use the `formData` to add the user's book to the `books` array.  It should not replace any existing books.
3. After adding a book, reset `formData` so both inputs become empty again.


### 7. Display the books

Create a `Books` component.  Lift your `books` state to `App.jsx`.

Use `map()` to display each book in the `books` array.

Show the title and author.
