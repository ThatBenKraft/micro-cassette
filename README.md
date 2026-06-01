# Micro Cassette Modeling Challenge

This project aimed to create a near-perfect model of an existing Olympus Pearlcorder L200 Microcassette Recorder.

## ✒️ CAD Modeling

For this project, I wanted to use Onshape to push my existing knowledge and learn more about the software. Using a pair of calipers, I slowly analyzed the product feature by feature and implemented them into a CAD model. I split up the work into two sections: the "player" and the "cassette", which would later be combined in a master assembly. The Onshape model can be found [here](https://cad.onshape.com/documents/584535d862f9ce6a22c739b0/w/741082f2d9f9fc632375144c/e/0052be58cd72a854ab431ed7?renderMode=0&uiState=6a1cdb539e9b7cae7414f79e).

<table align="center" style="margin: 0px auto;">
  <tr>
    <td align="center">
      <img width="1920" height="1080" alt="Reference 169" src="https://github.com/user-attachments/assets/b983e4bd-8cf2-4039-9f6a-cb7b00245e07" />
        Reference image
    </td>
    <td align="center">
      <a href=https://www.youtube.com/watch?v=KDI3o7nNw9k>
        <img width="1920" height="1080" alt="CAD Full Assembly Square Rect" src="https://github.com/user-attachments/assets/1c8b93e1-d493-4cb0-8c01-5ed3eda89a3f" /> <br>
        Click to watch modeling time-lapse
      </a>
    </td>
  </tr>
</table>

## ❌ Obstacles / New Techniques

Working with two major components — the cassette and the player — I knew there would be a mutual dependence between them where each's geometry would need to be based on the other. I also needed to create a method to replicate the thin sheet of aluminum used in much of the player's "holster". To tackle these, I used:

### Sheet Metal Modeling

<img width="400" height="310" alt="combined_sheets_diag" align="right" src="https://github.com/user-attachments/assets/5ce114ed-a32f-4beb-9e94-d1e6853c29d6" />

I noticed that sheet metal was used to create a small "holster" for the cassette on some of the interior components. Having worked with sheet metal fabrication, I recognized that this would have been created using various shearing, bending, and stamping methods. 

I worked to recreate these features with Onshape's built-in sheet metal modeling, which also allows you to understand how the piece will look and start in a flat layout.

<br clear="right"/>

### In-Context Modeling

<img width="400" height="228" alt="Context_Cropped" align="left" src="https://github.com/user-attachments/assets/50b0b806-5f38-4b21-9738-146ac835fa5e" />

The Onshape Learning Center was crucial in improving my knowledge of its over-arching strengths and use cases. To begin implementation, I used a meld of techniques, where the most important dimensions (cassette length, width, and height) were defined using global variables. I knew these values would likely not change at all with design iteration. 

Since the cassette tape would have more distinct features and the player effectively acts as its "holder", I first designed all its small features. I then created an assembly with the cassette and player combined in an approximate position and used that as a context to model the player details.

<br clear="left"/>

## 🛠️ Overlap Fix

Using Section View, I found areas and positions in the larger assemblies that resulted in self-intersecting geometry. Since this is modeling a real-life object, I worked to mitigate these issues through more context-aware spacing. This tolerancing practice helped me to understand the opening mechanism of the case.

<img width="1983" height="858" alt="overlap_fix" src="https://github.com/user-attachments/assets/b4a68d6e-5b01-4251-a9c9-3b6c7de5d919" />

## 🪄 Special Features

### Variable Tape Positon

I wanted to replicate the polyester magnetic tape that the cassette uses, and how each reel acts as a spool, winding the tape at each end. This was accomplished using a series of variables, with a larger tape position factor driving the "progress". I wrote a small script to allow for the reels to be driven in this process as well.

<div align="center">
  <img width="800" height="544" alt="small_gif" src="https://github.com/user-attachments/assets/76a81ddf-d148-4b19-b535-26a3112c62e3" /> <br>
  Select to enable animation
</div>

### Realistic Mates

Thanks to Onshape's intuitive part mating system, I created assemblies for each component that allowed for pushing buttons, scrolling the volume wheel, moving switches, rotating feed heads, and more. I then combined these sub-assemblies into a master assembly, where I defined larger-scope relationships to control how the cassette fit into the player.

<div align="center">
  <img width="800" height="563" alt="opening_anim_chop_44" src="https://github.com/user-attachments/assets/e814af7e-170f-424c-bdc8-345b039f5dbe" /> <br>
  Select to enable animation
</div>

## 📺 Rendering

I imported the model into Blender, and using realistic materials, rendered out an image of the model. I want to incorporate surface imperfections and animation in later versions.

<table align="center" style="margin: 0px auto;">
  <tr>
    <td align="center">
      <img width="1920" height="1080" alt="CAD Full Assembly Square Rect" src="https://github.com/user-attachments/assets/83b776b0-bf36-4546-b320-7a203fbf8769" />
      Finished model in Onshape
    </td>
    <td align="center">
      <img width="1920" height="1080" alt="first_render" src="https://github.com/user-attachments/assets/ebff05b1-27fc-4235-964e-2d4db8858b7e" />
      Model within Blender
    </td>
  </tr>
</table>
