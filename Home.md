# Google Summer of Code 2018 - Integrate NextCloud for Apache Airavata's Data Transfer Use Cases 

## Project Proposal
The goal of this project is to design and implement a Nextcloud module and replace the existing transfer of the files from the client applications via Hypertext Transfer Protocol (HTTP) and Secure File Transfer Protocol (SFTP) with the API’s of this module. The existing protocols to transfer the uploaded files via client application window differ from each other and run in different ways to establish the connection and transfer the files. The existing mechanisms involve the HTTP and SFTP in order to transfer the files from the client window. To effectively enable the unified mechanism and collaboration of the files with the quick and reliable way we plan to implement the file upload using Nextcloud API. The API’s of the Nextcloud will be targeted in order to transfer the files from the client window and save the files to the Nextcloud. The Nextcloud enables the developers to reliably establish and support an unified mechanism to transfer the files from different clients running on the different platforms. 
[View Complete Proposal](https://docs.google.com/document/d/1yAyA1xXTWT6keco2nNtzAcSc6e5wEouV-3sZfY8_gG8/edit?usp=sharing) 

## Work Description 
The first step of the project was to set-up the nextcloud and start the nextcloud with the users being able to login to the nextcloud server. At first, the nextcloud was configured to login with the keycloak and the user-saml app to enable the single-sign on so as to integrate the nextcloud with the apache airavata as airavata client users currently get authenticated with the Keycloak user backend.

To note that, Keycloak is an open source software product to allow single sign-on with Identity Management and Access Management aimed at modern applications and services. 

In order to achieve the same authentication from the backend the custom API was developed in order to connect the nextcloud and the airavata users in the backend, this was part of the first phase demo. In order to replace the custom API developed for the authentication of the nextcloud API in java the new nextcloud app was developed along with one of the Apache Developer. 

### Running nextcloud instance configured with the Nextcloud Airavata App hosted at the jetstream instance.
[Nextcloud Server](http://149.165.156.34)

Test credentials: 
                  username: airavatauser
                  password: Airavata!123

The users can login if they create the account at the link: 
[Seagrid Create Account](https://dev.seagrid.org/)

### Pull requests submitted:
1> Integration of the SEAGrid rich client to upload and download the files from the nextcloud. Airavata users can login and run the experiment with the seagrid rich client. The necessary changes were made in the seagrid rich client in order to upload, download and retrieve the files from the nextcloud server replacing the SFTP authentication with the 
[seagrid-rich-client changes](https://github.com/SciGaP/seagrid-rich-client/pull/5)

2> Nextcloud App Pull Request 
To achieve the authentication the nextcloud app was developed which is currently running at the following link:








