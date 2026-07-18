**Under construction.**

Ritchey–Chrétien (RC) telescopes are excellent tools for astrophotography. After all, Hubble Space telescope, the Keck telescopes, and the ESO Very Large Telescope are all using this optical design ([the link](https://en.wikipedia.org/wiki/Ritchey%E2%80%93Chr%C3%A9tien_telescope)).  With a right flattener, they can provide a large field of view with almost no aberrations (chromatic, spherical, coma, or astigmatism). But they also have a reputation for being hard to tune (collimate). 

The big part of it is due to the fact that people use wrong tools or methods for collimating these telescopes. This is in part because most of existing collimation tools or methods assume some form of geometric/mechanical perfection in these telescopes. Things like: assuming that the optical center coincides with the geometric center for the primary and secondary mirrors; assuming that the mirrors are located exactly at the center of the telescope tube; etc. These assumptions are not exactly true even for very expensive, research grade telescopes. And they are very much untrue for cheapest RC telescopes such as GSO and iOptron.

I strongly believe that the only proper methods of collimating RC telescopes is the one using real stars (unless you have an access to an interferometric optical bench at a factory), and specifically methods which do not assume any geometric/mechanical perfection, and rely solely on the optical properties of the scope. The well known example of this is so called DSI method, [described in detail](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=http://www.deepskyinstruments.com/truerc/docs/DSI_Collimation_Procedure_Ver_1.0.pdf&ved=2ahUKEwi19tjzlNCVAxXSnysGHcxrPV4QFnoECBcQAQ&usg=AOvVaw1TQ8YAhohC9_gr_IRXBo3x) by Rich Simons from Deep Sky Instruments in 2011.

The DSI method does work, and will result in a proper optical collimation of an RC scope, but it can be rather tricky or even frustrating, as you are dealing with out-of-focus images of real stars constantly deformed by the air turbulence (the seeing). I always wanted to come up with some form of automation when using this method, to make it much easier and more straightforward. 

And that's what you have here. With me providing the detailed algorithm and Claude.ai doing the low level programming in Python, the outcome is the Python script which partially automates collimation of both primary and secondary mirrors of RC telescopes, using out-o-focus images of real stars.

I made some important changes to the DSI method. First, I found it to be more convenient to work with inside focusing point (focuser is moved closer to the telescope, from the perfect focus position), versus the DSI's outside focusing point choice.

I did this primarily because this makes the secondary mirror collimation more straightforward, especially when using a large format camera. Look at this image made with my full-frame DSLR with my iOptron RC8 telescope, using the inside focus position:

<img width="2402" height="1598" alt="secondary_mirror" src="https://github.com/user-attachments/assets/add2e309-c860-429d-985f-4acbde32b2c9" />

In this particular case, the secondary mirror's optical axis (the orange dot) is not coinciding with the image center (the blue dot), so some collimation is needed (the secondary mirror screws need to be adjusted until the orange dot coincides with the blue dot). And one can easily see the important pattern here: stars near the optical axis are round, and become increasingly more elongated as you are moving away from the optical axis. Importantly, they are stretched in the way that they appear to be rotating around the optical axis. These are the properties which my collimation script is using to detect the current location of the optical axis.


Poorly collimated primary mirror:

<img width="750" height="750" alt="image" src="https://github.com/user-attachments/assets/7d9b3df3-ca87-4d20-b631-5c6e70d206be" />


Well collimated primary mirror:

<img width="750" height="750" alt="image" src="https://github.com/user-attachments/assets/c543264d-52b2-47c3-9cdf-c622de4efaba" />

See the [the discussion on CloudyNights](https://www.cloudynights.com/forums/topic/1005012-rc-collimation-assistance-scripts).