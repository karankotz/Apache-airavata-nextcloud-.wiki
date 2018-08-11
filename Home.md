# Google Summer of Code 2018 - Integrate NextCloud for Apache Airavata's Data Transfer Use Cases 

## Project Proposal
The goal of this project is to design and implement a Nextcloud module and replace the existing transfer of the files from the client applications via Hypertext Transfer Protocol (HTTP) and Secure File Transfer Protocol (SFTP) with the API’s of this module. The existing protocols to transfer the uploaded files via client application window differ from each other and run in different ways to establish the connection and transfer the files. The existing mechanisms involve the HTTP and SFTP in order to transfer the files from the client window. To effectively enable the unified mechanism and collaboration of the files with the quick and reliable way we plan to implement the file upload using Nextcloud API. The API’s of the Nextcloud will be targeted in order to transfer the files from the client window and save the files to the Nextcloud. The Nextcloud enables the developers to reliably establish and support an unified mechanism to transfer the files from different clients running on the different platforms. 
[View Complete Proposal](https://docs.google.com/document/d/1yAyA1xXTWT6keco2nNtzAcSc6e5wEouV-3sZfY8_gG8/edit?usp=sharing) 

## Work Description 
The first step of the project was to set-up the nextcloud and start the nextcloud with the users being able to login to the nextcloud server. At first, the nextcloud was configured to login with the keycloak and the user-saml app to enable the single-sign on so as to integrate the nextcloud with the apache airavata as airavata client users currently get authenticated with the Keycloak user backend.

To note that, Keycloak is an open source software product to allow single sign-on with Identity Management and Access Management aimed at modern applications and services. 

In order to achieve the same authentication from the backend the custom API was developed in order to connect the nextcloud and the airavata users in the backend, this was part of the first phase demo. In order to replace the custom API developed for the authentication of the nextcloud API in java the new nextcloud app was developed along with one of the Apache Developer. 

Running nextcloud instance configured with the Nextcloud Airavata App hosted at the jetstream instance.\
[Nextcloud Server](http://149.165.156.34)

Test credentials: \
                  username: airavatauser \
                  password: Airavata!123 

The users can login to the nextcloud instance if they create the account at the following link: \
[Seagrid Create Account](https://dev.seagrid.org/)

## Pull requests:
1> Integration of the SEAGrid rich client to upload and download the files from the nextcloud. Airavata users can login and run the experiment with the seagrid rich client. The necessary changes were made in the seagrid rich client in order to upload, download and retrieve the files from the nextcloud server replacing the SFTP authentication with the nextcloud API.\
[seagrid-rich-client changes](https://github.com/SciGaP/seagrid-rich-client/pull/5)

2> Nextcloud App Pull Request 
To achieve the authentication the nextcloud app was developed with one of the Apache developer, and the pull request submitted to modify the app in order to talk to get the users authenticated from the oAuth token is at the following link.\

3> Implementation of the WebDAV Adapater in Apache Airavata 
In order to fulfill the advanced data transfer use cases the WebDAV adapter is implemented with all the details as mentioned in the pull request description at the following link.\
[Implementation of WebDAV Adapter in Apache Airavata](https://github.com/apache/airavata/pull/205)

4> Implementation of the client changes for the PGA admin portal to add a new data movement interface and support WebDAV Adapter in the airavata-php-gateway repository.\
[PGA Data Movement Interface Changes to support WebDAV Adapter](https://github.com/apache/airavata-php-gateway/pull/83)

5> Additional pull request contributed to the nextcloud java-api repository to download the files and folders in the backend modules.
[API Methods to download the file and folder.](https://github.com/a-schild/nextcloud-java-api/pull/11)

## Mailing List Communications Link:
[Apache Dev List eMails communicated](https://markmail.org/search/?q=airavata+karan+kotabagi#query:airavata%20karan%20kotabagi%20from%3A%22Kotabagi%2C%20Karan%22%20order%3Adate-forward+page:1+state:facets)


## End to End Demo from the Seagrid-rich-client

##






