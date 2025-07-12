# 6/3/2025  


For Grand Challenge project, I am not expected to put something in the market place. Making a mobile app and putting it on Google Play and/or Apple Store takes a significant amount of time.  

Prior Students:  
Bulk Processing $20 subscription to Anthropic for stable diffusion. 

Augie has two unused/rarely used nodes that are perfect for stable diffusion. Augie has powerful GPUs. Could make a pipeline to Augie. Another professor suggested using Google Colab, but would have to be a pro account due to GPU limitations. Could pay for pro for a couple of months. 

There is diggusion.net which you could run. It is only a couple an hour. Chose the automatic 11 UI. 
Use cloud provider, provide authentication, use API. 

Look into GitHub Student Pack.

Could perform background removal through stable diffusion. Can chose specific models which are good at specific things and use a standard prompt. Stable diffusion takes negative prompts like Not Safe for Work in order to ensure specific things aren't generated. Sometimes Professor Obermyer uses mangled, distorted, etc. as key words. 

Spotify wrapped idea. Could filter out specific items. For instance, items you where cause it is extremely cold or rainy. Similar to how you would want to filter out sounds you play for sleep or for your baby on Spotify.  

Can create wire frame and store copies. Then you can have logs of things you tried and didn't like in order to make sure you don't perform repetitive tasks.  

Non functional user stories can decide tech stack. Can find what is most important to the app. For example, integration, security, etc. These important features can help point to a specific architectural pattern. Functionality can be revisited. Example, if you want to provide cross platform support, you would consider something specific. Wouldn't want to use SQL Lite because you don't want to store data locally. Need external storage that is not on the device.

Native and Node dependencies can be weird and have glitches. MAKE SURE TO TAKE THIS INTO ACCOUNT FOR TIMING.

Expo Builds vs EAS expo builds. 

Make sure that if you are using AI it is up to date in its recommendations. For instance, one student 

Flutter expert - Nick Langone.  

Images must be stored in binary storage. Need to store their labels, tags, meta data about the image, ex. color, etc. Users would be structured data. Would need to use a two pronged approach. Use something like an S3 bucket for image because they don't store well in databases. Example would be to keep a reference to the binary item in the database. Store the binary id for the clothing item picture and then fetch that bucket. Relational Database - Shirt is in a closet which have extension associated. Could then lazy fetch a thumbnail image or full resolution image depending on scenario. Can gain experience with images. 

Deal with the results of query, pagination, etc. Pagination is how many images to show on a page. How to get the next set of images for the next page.  

Will need to define some window size and crop of the image matters too. Want to fill up the space. Image quality can use perfect images for grand challenges. 

Look into image AI. For instance, there is outpaining which fills in missing portions of an image. Additionally, look into Infill.  

Could use Clip, a stable diffusion tool, to generate image description and meta data about image. For instance, if an image of an ocean with a beach can see if it gives an image description with key words that can be used for tagging. 

Could focus efforts on building an image processing pipeline. Can do this instead of the application but make it useful for the application.  

Text removal - Message on a shirt to remove (Use clipdrop.co)  

Automatic 1111 - A ton of options. 

Create a Python Notebook or something. Each step will do one thing. Example, remove background, remove text, etc. So, you are processing an image from source and putting it in some destination. Write as a pure Python script in backend python. Something will kick off the process. This could be through a set schedule, upload of an image, when an image is available, etc. Then the pipeline starts processing the images and stores them in the database.   

ComfyUI - Make manual workflow and then write the code  

Gather a person wearing outfits, an image of a clothing item on a white sheet, and walk through how the application will be used. Then see which is the easiest approach for users. Test images like selfies to see how the straightening AI will work at that angle.   

Think through big picture. Want to know how to put pieces together to get to the goal.  

Can create paper wireframes and send then to Professor Obermyer.  

Can split project into phases and only work on 1.  

Server side - Spring working with database. Mobile client from API take in request. You do more algorithmic work and no UI.  

Possible request from client. Course grained or fine grained UI, a lot or a few little requests (Micro services).  

Server side and persistance layer architecture. 

Fundamentals of Software Architecture - Neil Ford and Mark Richard - Awesome book.  

Architectural - layered architecture. Likely what I did for senior thesis with Node.  

Layered monolifot and pipeline pattern.  

10 rows per page from front to end. Write query, give index, feed index, cursor wants to cache results, too many results. Don't want to bring down database server.  

Keep wiki entries as you go along practically becomes report whether works out or not. In the end, you can merge them into one big report. 
She will read the draft once done and give directions.  

Want images and diagrams 



To Do: 

Research Architectures  
Research Tech Stacks for Mobile Applications  
Research pipelines with python backend scripting
Research integrating pipeline with server side code 
Decide whether or not to use perfect images or to work with image processing
Infill
Clip  
Look into ComfyUI


7/11/25
Spring Boot Import Learning Points: 
Inversion of control
Injecting objects during runtime
Annotation based configuration

If you follow convention over configuration learning hurdle shouldn't be too bad.
There is a plain old Java object
Annotations and routing 

Make sure you use the correct Java and Spring Boot versions 
Need to use Java EE for Spring

There are Spring Tools for Eclipse

Mobile app or Webpage: 
Could make a mobile facing website 
Responsive to screen size. On a big screen it takes up the full page, on a smaller device these objects are placed vertically. 

Can use libraries with built in responsiveness so you don't have to handle yourself.

How would you handle images to adapt to different screen sizes? Percentage fill of where you want to position the element

Set aside size of image window (example 70% of width and height of page)

Could use Django or Spring Boot - Professor Obermyer would help learn along the way

MongoDB - json documents. The general design focuses on performance. Performance will have eventual consistency on order of a second. Do not expect us to engineer for performance in Grand Challenges.  

React Native is difficulty to debug

Would need to set up a server if I wanted to do CD. Not necessary for this project but could be good to learn. Okay to just work locally. 