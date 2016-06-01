# Meeting  May 31, 2016

## Subject  

User Story first definitions

## Objectives

Copy docker work environement. 

Select and describing first user story  iterations.

## Actors 

Jorbel, 
Kindelan, 
Pitterson,  
Dionis


## Content of the meeting

Copy Virtual Machine (VirtualBox) with docker work environement. 

Analize User Story 1´s  and about global project. 

Doubt about project.

Work organization and divition

## Action plan

Kidenlan send Dionis one website init propouse 1/6/2016.
Kindelan work in website´dessigned in User History 1. 
	
	Dionis work in web services: 
	 searchTestimonyFormationCenter( name)
		return: 
			[FormationCenter 
			   courses: [
			      course:{				    
				      testimonies: [
					    testimony:{
						    user: florian
							text: "Super"
							date: 3/6/2016s
						}   
					  ]
				  }
			   ]
			
			]
	If name is empty return all testimonies else only testimonies asociated to Information Center iqual "name".		
	
	searchAllFormationCenter():
		  return:[
		       name: Bordeux,
			   id: 31231231231
		     ]
			 
Pitterson work in web services: 
		searchFormationCenterGeo( lat, long)
			return:[
		       name: Bordeux,
			   id: 31231231231
		     ]
			 
			 
		searchCoursesByName( formationCenterName)	 
		return:[
		       name: Bordeux,
			   id: 31231231231
		     ]

Formation Center data type proposoal: 

    FormationCenter definition: 
	
	FormationCenter {
	   name:
	   places :{
	       [
		     {
			    adress: Bordeux, rue #23,
				latitud: 23.4,
				longitud:34.4			  
		      }, 	  
			  {
			    adress: Bordeux, rue #23,
				latitud: 23.4,
				longitud:34.4			  			  
			  }
		     ] 
		   }
		courses: {},
		operators:{},   
		features:{},   
		point: 5   
	   }


Proposal for florian: 
 * Why not get formation sucessful and Formation Center sucessful and then show the Formation Center better.
    
	
Questions for florian about: 
 
  * What are the Global Services for you: 
		Eje: Contact, Faq, Site Map. 
		
  * If users are not login why  visitor and unidentified visitor are defined.

  * The quality of the customer to which it refers is about  search website    Training Center or Formation.
	
  * Testimonials are about the search website  Training Center or on courses that have been passed .
	
  * Are unique  the Training Centers's names. ?
	
	
 * The state of the art images you send have almost everything you want.
	Which things that would make our unique our system to get a good place in the competition .
	
	
* We need to define a Issue study the Google Maps API aimed have a search module and editing maps. 
		Proposal: 6 days.
		Assigned: Kindelan.

* We nees to define a Issue study the MangoPay API aimed have a pay  and management wallet module.
		Proposal: 6 days.
		Assigned: Dionis.

Next metting  3/6/2016 4:00 pm we will analyze User Story 3 and 4 because User Story 2 depends the Google Map Issue.
