Chosen API: Flickr api

Social networking has become a major component of today’s society, but it is still difficult for creative innovators, like photographers and film-makers, to find like-minded people to collaborate on a project with. Online networking sites like LinkedIn have allowed people to connect in a professional setting, but there is no network geared entirely for hobbyists. Moreover, while creators can reach out to their immediate network for collaborative projects, it is difficult to share concepts and ideas privately. It is equally difficult for people looking to collaborate on said project to see if it is something that they are interested in working on.

I propose a solution to this issue by providing a space for artists to publish their initial ideas for a project. Users will be given access to active projects, and will be able to filter by category. The website will facilitate communication between budding creators, and allow users to pick and choose projects by performing a swiping motion. Artists who receive requests from potential collaborators will be able to allow or deny their participation in a particular project. This space will allow a a project to go from a collection of ideas to reality. 

Three potential domain objects include:
1.	Projects – a list of active projects with requirements
2.	Profiles – a list of artist and collaborator profiles
3.	Categories – a mechanism to filter results

Three potential users for my domain include:
1.	Artists – users who want to publish an idea for a project, in the hope of finding potential collaborators
2.	Potential collaborators – users who are looking to collaborate on an existing project idea
3.	Employers – users who are researching potential candidates and want to see the projects they are currently working on

Three goals “Artists” could accomplish using my website:
1.	Find collaborators for their project idea
2.	Develop their project idea by communicating with potential collaborators and updating their project progress
3.	Complete projects and advertise them for potential jobs, etc.

Three goals “Potential collaborators” could accomplish using my website:
1.	Find existing projects that interest them quickly and easily
2.	Effectively “apply” to be apart of an existing project
3.	Complete projects and advertise them for potential jobs, etc.

Three goals “Potential employers” could accomplish using my website:
1.	Review the previous work of potential candidates
2.	Review the current work of potential candidates 
3.	Researching artist to recruit for interviews, employment, etc.

Possible relations an “Artist” could have include:
1.	Communicating will “Potential collaborators” about a particular project
2.	Receiving messages from “Potential employers” about a professional opportunity

Possible relations a “Potential collaborator” could have include:
1.	Reviewing and choosing the ideas of “Artists” that he/she would like to collaborate on
2.	Receiving messages from “Potential employers” about a professional opportunity

Possible relations a “Potential employer” could have include:
1.	Reaching out to “Potential collaborators” about job opportunities 
2.	Reaching out to “Artists” about job opportunities
3.	Reviewing the work of “Artists” and/or “Potential collaborators”

Possible relations an “Artist” could have with domain objects include:
1.	Create a “project” idea
2.	Review collaborator/other artist “profiles” and “skills”

Possible relations a “Potential collaborator” could have with domain objects include:
1.	“Apply” to collaborate on an active project, and filter results by “categories”
2.	Review “requirements” for active projects

Possible relations a “Potential employer” could have with domain objects include:
1.	Review collaborator/other artist “profiles” “skills” for hire
2.	Filter results by “categories”

Domain to domain relationships:
1.	A Category has many Projects
2.	A Project has many Requirements 
3.	A Profile has many Skills
4.	A Project has many Collaborators
5.	A Profile has many Projects (ongoing and previous)
6.	A Category has many Sub Categories 


