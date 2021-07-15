Angular is a TypeScript-based web development framework that helps in building single page application. 

## About Angular
* Angular is developed by Google
* Angular 1 (Angular JS) was introduced in 2010
* Then it was rewritten and released as Angular (Angular 2) in 2016
* The Angular 2 is considered the base version
* The current version is Angular 10 released on June 2020
* A new version gets released every 6 months.
* The versions are back ward compatible.

## What is Angular
* Angular is a framework to build client side application
* This builds SPAs (Single page application)
* The html view gets loaded without refreshing the page or navigating to other pages.
* Angular uses typescript.

## Advantages 
* Angular follows modular design (components)
* So codes are reusable and easy to maintain
* Inbuilt features like routing, services, validations etc.
* Codes are unit testable


## Pre-requisite
* Install Node JS  (`node -v`)
* Install Visual Studio Code
* Check npm is installed too (`npm -v`)

## Setup Angular CLI
`npm install -g @angular/cli`
 
Check the cli version `ng --version`
## Create first project
`ng new my-app`
<br>just answer 'no' to all the questions & select default CSS

## Start the App
`ng serve`

we can start and open in one command use `ng serve --open`

## Launch the App
`http://localhost:4200/`

## Install Boot Strap
Boot strap offers some really good CSS styles so we can use it.
<br>`npm install --save bootstrap@4`
<br><br>Then go to `Angular.json` file -> under `styles` node give the below path
<br><br>`node_modules/bootstrap/dist/css/bootstrap.min.css`