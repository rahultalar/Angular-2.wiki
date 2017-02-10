## Create new app
open node.js command prompt got to desired folder and run below command 
`ng new flipcart --skip-git --prefix fc`

This will generate new folder with flipcart name and required files

## open folder in visual studio code and load the flipcart folder

## in visual studio code got to view->> Integrated terminal and run below command to run the project 

`ng serve`

This is load the angular app on http://localhost:4200/

## install Augury plugin for chrome

## create new component 
 add new folder 'products' under app folder 


 Create new comopenent product-list are running below command in products folder

ng g c product-list --flat


#Angular Directive 
structural directive start with * 



#Angular Binding

## property bindings

interpolation
`<img src="{{product.imageUrl}}">`

Porperty Binding
`<img [src]="product.imageUrl">`
`<img src="http://openclipart.org/{{product.imageUrl}}">`


## handling events with event bindings
## handling input with two-way bindings
two-way binding is applied to input elements

imagine banana in a box 

<input [(ngModel)]='listfilter' >

## pipes


Pipes transform bound properties 

build in pipes 

## Component Lifecycle Hooks

COMPONENT LIFECYCLE

CREATE -> RENDER -> CREATE and RENDER its CHILDREN -> PROCESS CHANGES (when databound property change) -> DESTROY



