# Introduction

This is a basic local web server that allows for file uploads and displays them on all devices connected to the same local network with access to a browser. Originally, I created it to enable my grandfather to easily view some PDFs on his TV, but it also helped me improve my cybersecurity and web knowledge for my college work (im a beginner and i rushed the proyect because the lack of my free time). I published it publicly because it utilizes a strong foundation of technologies that should be included in all homemade or local servers.

This project was made using Node.js on the back end, while the client utilizes vanilla HTML, CSS, and JS. These are the strong points in terms of practicality and cybersecurity for this project:

* **Local Only**: The server is configured to only listen to Ethernet petitions, which means that only machines connected to the same network (i.e., connected to the same Wi-Fi) can access the application. For external users, it will be completely invisible. However, note that if someone knows your local IP address, they can falsify their identity to be part of your network. While this is rare, it can happen if someone with malicious intent is stalking you. That's why the project follows the next point

* **Password + asymmetric encryption**: The first step of the application is to request password verification, which can be configured from the config.json file. Since homemade servers don't have access to the HTTPS protocol, the password is encrypted with asymmetric encryption to protect it from "man-in-the-middle" attacks. The project uses the Forge.js library for this protection layer. Note that this is a slow but secure encryption system, so it's only used to protect the password. This means that files may be visible to a "man-in-the-middle" attacker, but they will not have access to upload anything to your machine.

![image](https://user-images.githubusercontent.com/43678645/229348556-0c4c933e-452a-4770-85bd-5c414f544ff5.png)

* **Dynamic htm**l: All of the HTML is generated dynamically in an empty file, where it injects all the necessary HTML components following a framework structure. This means the web application follows a "state machine" dynamic that gives extra control to the server by not allowing the client to request specific files. There are only two URL paths: "/" for the file menu and "/upload" for the file uploader.

* **No cookies**: Just live POST and GET petitions

* **Avoid external libraries at the front**: The project is made with vanilla HTML, CSS, and JS, avoiding extra libraries or frameworks to maximize machine compatibility and avoid broken dependencies over time. It only uses Forge.js for encryption and has the file locally stored.

## Future TODO:
- Implement symmetric encryption to encrypt all the client-server comunications (its already a little bit done).
- Include some cookies to renovate client-server verification in short time periods.
- Add some extra error messages ,some are not included to proposely be as invisible as posible but for some others, its just a testing thing.
- Add some extra style and animations to be more user-friendly.
- Some text may be in spanish, i should fix that.
- I didnt tested it on movile, i should probably make it more responsive.
- Allow the user to delete files.


# How to launch the server.

**1. Configure the back-> config.json** 
![image](https://user-images.githubusercontent.com/43678645/229352557-b95627e9-5a81-479b-8eaa-7003b0cd61ef.png)

    * password: the password to autentificate an user.
    * permited_files: The type of files that the server allows to acept (its verified by both server and front.
    * max_size: Max size of the storage in MB.
    * max_files: Max number of files able to store.
    * lock_view: if true, will ask the user to authentificate with the password  

**2. Go to your terminal --> /back --> node server.js** 


**3. You can now access from your browser with "http://SERVER_IP:PORTCONFIGURED/" by default its configured on PORT 9000, so "http://SERVER_IP:9000/".
It has two paths:** 

- "/" --> Menu: it will display a menu with all the avaible files 

![image](https://user-images.githubusercontent.com/43678645/229351015-ef099487-db17-4800-8355-b280cba0fd40.png)
![image](https://user-images.githubusercontent.com/43678645/229350952-ebcc1bf9-0a1f-45ac-8e8e-ee2eea377578.png)
![image](https://user-images.githubusercontent.com/43678645/229350979-59225aeb-1369-4ec2-abca-cfe96fdc983a.png)


- "/upload" --> Will give you access to uploading files
![image](https://user-images.githubusercontent.com/43678645/229351015-ef099487-db17-4800-8355-b280cba0fd40.png)
![image](https://user-images.githubusercontent.com/43678645/229351095-0406513c-3dfe-4382-a834-644748c4a338.png)

# How it works

## Front
As mentioned before, it works dynamically. Its based on the empty.js, wich consist on a main "next()" function which is able to update the page to the next view. It just needs the url to the view and the **inner password**. This second password is not visible for any user, its just part of the encriptation process, right now is a placeholder to implement the symetric implementation.

![image](https://user-images.githubusercontent.com/43678645/229354303-8b778e34-3a08-407a-8222-2fe51e44ba5c.png)

## Back
All is managed in this four files:

![image](https://user-images.githubusercontent.com/43678645/229354414-5ec6ade7-ff6f-4730-b586-be24995d2786.png)

- server.js :Manages all the server petitions
- serverCryptoUtils : Its a module that contains all the key cryptography functions
- storaheUtils: Its a module that manages all the storage.
- utils: Just contais a function to console.log the headers recived in each petition

