# How to add more music
**This is for both types of this loading screen, but recommended for the webserver only**

a) Open index.html using a editor (Eg; NotePad++) and copy the below

`if(a==**#**)
{
document.getElementById('soundtrack').innerHTML="<audio id='background_audio1' loop autoplay><source src='**http://mydomain.com/song.ogg**' type='audio/ogg'></audio>";
}`

Replace the # above with a number above whats already there. If you look at the `if(a==0)` it should start a 0 and go up.

Get the next number in line and paste above the top `if(a==4)` line.

change the number and then change the
`var a = Math.random()*5;`
with a number higher.
