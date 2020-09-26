Welcome to the She-only-paints-with-bold-colors-she-does-not-like-pastels. wiki!
function setup() {
 
  createCanvas(1000, 800);
  background(0,300,0);
  img = loadImage('image.png'); // Load the image
  
}

function draw() {
    
 // Displays the image at its actual size at point (0,0)
  image(img, 0, 0);
  // Displays the image at point (0, height/2) at half size
  image(img, 0, height / 2.4, img.width / 1, img.height / 3);
  
  strokeWeight(2)
  fill(100,100,200);
  ellipse(mouseX,mouseY,50,10);


}