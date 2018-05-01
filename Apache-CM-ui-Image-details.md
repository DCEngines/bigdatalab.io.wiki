# Apache CM-ui Image details

![BigDataLab Apache CM-ui Image Details](https://github.com/DCEngines/BigDataLab/blob/update_wiki_image/bigDataLab_wiki_resource/images/BigDataLab_Apache_Portainer_Image_Details.png)

One can see the image details of an image by clicking the image listed on Images list. Following are sections in the Image details:
* **Image Tags:** One can click on the download icon to pull an image or on the trash icon to delete a tag.

* **Tag the image:** One can tag the image. if tag not specified, the latest will be used as a tag. 

* **Delete this image:** one can click this button to delete the image.
* **Image details:** 
  * **ID:** Image ID.
  * **Size:** Size of the image. 
  * **Created:** Time when image created.
  * **Build:** build information.
 
* **Dockerfile details:**
  * **CMD:** The command to be executed when running the image.
  * **ENTRYPOINT:** The command to run as executable.
  * **EXPOSE:** Ports that can be accessible from hosts. 
  * **ENV:** Environment variables that will be set in the container.

* **Image layers:** This is shows all the layers that create the image with size and instruction.