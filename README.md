# Simpal-image-editor
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple Image Editor</title>
  <style>
    body { font-family: Arial; text-align: center; background: #f5f5f5; padding: 20px; }
    .tools { margin: 10px; }
    input, select, button { margin: 5px; padding: 8px; }
    canvas { margin-top: 20px; border: 1px solid #ccc; }
  </style>
</head>
<body>

  <h2>📷 Simple Image Editor</h2>
  <input type="file" id="upload" accept="image/*"><br><br>

  <div class="tools">
    Width: <input type="number" id="width" placeholder="Width">
    Height: <input type="number" id="height" placeholder="Height"><br>

    Quality (%): <input type="number" id="quality" value="80"><br>

    Format: 
    <select id="format">
      <option value="image/jpeg">JPG</option>
      <option value="image/png">PNG</option>
      <option value="image/webp">WEBP</option>
    </select><br>

    Background:
    <select id="bgColor">
      <option value="transparent">Transparent</option>
      <option value="white">White</option>
      <option value="black">Black</option>
      <option value="red">Red</option>
      <option value="blue">Blue</option>
      <option value="green">Green</option>
    </select><br><br>

    <button onclick="processImage()">Convert & Download</button>
  </div>

  <canvas id="canvas"></canvas>

  <script>
    let uploadedImage = null;
    const canvas = document.getElementById("canvas");
    const ctx = canvas.getContext("2d");

    document.getElementById("upload").addEventListener("change", function(e){
      const file = e.target.files[0];
      const reader = new FileReader();
      reader.onload = function(event){
        uploadedImage = new Image();
        uploadedImage.src = event.target.result;
        uploadedImage.onload = () => {
          canvas.width = uploadedImage.width;
          canvas.height = uploadedImage.height;
          ctx.drawImage(uploadedImage, 0, 0);
        }
      }
      reader.readAsDataURL(file);
    });

    function processImage(){
      if(!uploadedImage) return alert("पहले इमेज अपलोड करो!");

      let w = parseInt(document.getElementById("width").value) || uploadedImage.width;
      let h = parseInt(document.getElementById("height").value) || uploadedImage.height;
      let quality = parseInt(document.getElementById("quality").value) / 100;
      let format = document.getElementById("format").value;
      let bgColor = document.getElementById("bgColor").value;

      canvas.width = w;
      canvas.height = h;

      if(bgColor !== "transparent"){
        ctx.fillStyle = bgColor;
        ctx.fillRect(0,0,w,h);
      }

      ctx.drawImage(uploadedImage, 0, 0, w, h);

      const link = document.createElement("a");
      link.download = "edited-image." + format.split("/")[1];
      link.href = canvas.toDataURL(format, quality);
      link.click();
    }
  </script>

</body>
</html>
