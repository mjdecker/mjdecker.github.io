---
title: "Project: Refactoring"
layout: markdown
---

# Project: Refactoring

## Objective(s)
* To practice comprehending an existing software project
* To practice applying a set of refactorings
* To instill good programming practice by testing and committing each step individually

## Overview
* Perform refactorings on video_store project
* README.md and BUILD.md give information about the project and building

## Details
* You will perform a number of refactorings:
* Each refactoring must preserve the behavior (tests must pass)
* Commit after performing each refactoring
* You may develop elsewhere, but final code must compile and run on class VM using the supplied build system
* Try to perform each by yourself first. If you run into trouble, Fowler’s Refactoring book runs through this in Chapter 1 (but in Java instead of C++)

## Refactorings
* Perform the following refactorings:
	* Amount Calculation Refactorings
		1. From `Customer::statement()`, extract method `amountFor()` for determining the amounts of each line (a comment identifies associated code). Do not rename variables
		2. The variable name `each` which was taken from statement() has now become the parameter for `amountFor()` and is poorly named. Rename the parameter to `aRental`
		3. `amountFor()`` uses information from `Rental`, but not `Customer`. Perform Move Method from `Customer` to `Rental`. Name the new method `getCharge()`
		4. Now `thisAmount` (in `statement()`` is a temp that is set once and never changed, Replace Temp with Query
		5. The loop in `statement()`` is computing multiple things here. `totalAmount` is a temp that belongs to one of the calculations. Replace Temp With Query: `totalAmount` with a method `getTotalCharge()` that computes the total cost. This will promotes reuse
	* Frequent Renter Point Refactorings
		1. From `Customer::statement()``, extract the code calculating frequent renter points for a single rental and put it in a method `getFrequentRenterPoints()` (a comment identifies associated code)
		2. `getFrequentRenterPoints()` uses information from `Rental`, but not `Customer`. Perform Move Method from `Customer` to `Rental` (no rename)
		3. `frequentRenterPoints` is a temp tied in with the statement printing calculation. Additionally, its final value is used in only one place. Replace Temp with Query: replace `frequentRenterPoints` with a method `getTotalFrequentRenterPoints()` that computes the total frequent renter points
	* Moving Functionality to Where it Belongs
		1. The switch statement in `Rental::getCharge()` is based on an attribute of another class. Move Method: `getCharge()` from `Rental` class to the `Movie` class. `Rental::getCharge()` will remain as a delegating method
		2. `Rental::getFrequentRenterPoints()` also varies with the type of movie. Move Method: `getFrequentRenterPoints()` from `Rental` to Movie. `Rental::getFrequentRenterPoints()` will also remain as a delegating method
	* Replace Conditional with Polymorphism - There are several types of movies with each having different behavior. Time for inheritance. We will perform a Replace Conditional with Polymorphism, however, need to do some others first.
		1. Problem: a `Movie` can change its classification, but an object can not change. Fortunately, we have a refactoring for this: Replace Type Code with State/Strategy. Here, `Movie::price_code` will be changed into an object that will know how much it charges and how much frequent renter points it has. As we want to avoid other classes knowing of this hierarchy, the `Movie` class will need to convert the int `price_code` to/from the appropriate class in the get and set methods. To enable that, we first need to Self Encapsulate Field: `price_code`. Hint: Something in the constructor needs changed
		2. Now, Replace Type Code with State/Strategy. Introduce the base class `Price`, and subclasses `ChildrensPrice`, `NewReleasePrice`, and `RegularPrice` with each having a method `getPriceCode()` that returns its price code (the base class should declare it as pure virtual). Hint: You will need to give a forward declaration of `Price` (i.e., just a class declaration) in `Movie.hpp`, and you will also need to dynamically allocate (new operator) in `setPriceCode()`. You will need to follow the Rule of Three (add a copy constructor, destructor, and copy assignment (`operator=`) to Movie). If you make a new file(s) for the `Price` classes, you will need to update the `Makefile`. Although, not good practice, you may put them at the top of `Movie.cpp`, instead.
		3. Move Method `Movie::getCharge()` to `Price`. `Movie::getCharge()` will also remain as a delegate method.
		4. 	Replace Conditional with Polymorphism to decompose/remove the switch statement in `getCharge()``. Each subclass will return its own price and the base class `getCharge()`` can be made pure virtual.
		5. 	Repeat Move Method/Replace Conditional with Polymorphism for `Movie::getFrequentRenterPoints()`. `Movie::getFrequentRenterPoints()` will as remain as a delegate method.

## Submission Requirements
See Canvas

## Grading Criteria
* You have used [good commit messages](https://cbea.ms/git-commit/)
* You have committed incrementally
* You have committed and pushed the completed exercise
* Followed the class [coding standards](https://mdecker.net/standards/coding-standards.html)
* If it compiles and runs without assertion failure
* Performing each refactoring correctly
* Not modifying behavior
* One refactoring done per commit
