<p align="justify">
The 3D Change Detection Plugin (3DCD) is designed to handle various different scenarios and use-cases, the only limitation is the imagination of the user, that said, here are a few example use cases for the Plugin:
</p>

<h3>1. Erosion/Deposition in a Watershed.</h3>
<p align="justify">
The first example use case is a quick analysis of the changes in a particular watershed over a time-period. This is primarily the comparison of two temporally different DEMs of a watershed (Figure 1), the 3DCD plugin will automatically re-sample the two DEMs, caluculate the changes between them and highlight the areas where there is increase (Deposition) and areas where there was a Decrease (Erosion), additionally also allows the user to produce error maps (theory behind which is explained in the Error Possibility page of the Wiki) and to use a mask to clip the area of analysis. <br/> </p>
<img src="https://i.imgur.com/UeVDESe.png" width="960" height="500"> <br/>
<i>Figure 1: Two temporally Different DEMs of the Watershed as the input </i> <br/> <br/>
<img src="https://i.imgur.com/DZnqf9m.png" width="280" height="340"> <br/>
<i>Figure 2: The parameters used to run the 3DCD plugin </i> <br/> <br/> 
<img src="https://i.imgur.com/qGuzEqB.png" width="960" height="500"> <br/>
<i>Figure 3: The Outputs, highlighting the changes </i> <br/> <br/>
<img src="https://i.imgur.com/XaIUCaQ.png" width="960" height="500"> <br/>
<i>Figure 4: The Outputs in 3D View </i>

<h3>2. Damage assessment in a Disaster.<h3/>
<p align="justify">
One of the main reasons behind the development of the 3DCD plugin was its potential for initial damage assessment using the High Resolution DSMs typically derived from UAS. The spread of UAS has meant that it is becoming easier to obtain good high quality data, but converting this data into actionable knowledge is often a cumbersome process. The 3DCD plugin aims to make this process painless, easy and accessible. <br/> </p>
<img src="https://i.imgur.com/N8D0BeN.jpg" width="480" height="250"> <img src="https://i.imgur.com/n5g2LA7.jpg" width="480" height="250"> <img src="https://i.imgur.com/CNcTkoE.jpg" width="480" height="250">
<br/>
<i>Figure 5: The initial Damage assessment results, on high resolution DSMs, clipped on building footprints, Red areas highlight damages (Loss in Building volume)  </i> <br/>

