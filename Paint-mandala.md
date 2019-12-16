Desprès d'adjuntar l'imatge, creem el codi per poder pintar al apretar el botó esquerra del ratolí i que la imatge pinti seguint el ratolí:

`pinta = false;
x = 0;
y = 0;`

`function draw() {
   if(mouseIsPressed){
    pinta = true;
  }
  else{
    pinta = false;
  }
  
  if(pinta){

  image (img1, mouseX,mouseY,100,100);
     }
  x = mouseX;
  y = mouseY;
  
}
`


![paint mandala](https://github.com/Ananart/Paint-imatge/blob/master/dibuix%20mandala.jpg)