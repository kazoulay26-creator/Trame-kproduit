<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Trame Produit - Version Finale</title>
<script src="https://cdn.jsdelivr.net/npm/qrcode/build/qrcode.min.js"></script>
<style>
  body { font-family: Arial, sans-serif; margin: 20px; }
  input, button { margin: 5px 0; padding: 8px; width: 100%; max-width: 400px; }
  img { max-width: 200px; display: block; margin-top: 10px; }
  #qrcode { margin-top: 10px; }
</style>
</head>
<body>

<h2>Trame Produit - Version Finale</h2>

<label>Nom du produit:</label>
<input type="text" id="productName" placeholder="Nom du produit">

<label>Code produit:</label>
<input type="text" id="productCode" placeholder="Code produit">

<label>Ajouter une photo:</label>
<input type="file" id="productImage" accept="image/*">

<button onclick="generateAndSend()">Générer & Envoyer sur WhatsApp</button>

<div id="preview">
  <h3>Aperçu:</h3>
  <p id="nameDisplay"></p>
  <img id="imgDisplay" src="" alt="" />
  <div id="qrcode"></div>
</div>

<script>
function generateAndSend() {
    const name = document.getElementById('productName').value;
    const code = document.getElementById('productCode').value;
    const file = document.getElementById('productImage').files[0];

    // Afficher nom
    document.getElementById('nameDisplay').textContent = name;

    // Afficher photo
    if(file) {
        const reader = new FileReader();
        reader.onload = function(e) {
            document.getElementById('imgDisplay').src = e.target.result;
        };
        reader.readAsDataURL(file);
    }

    // Générer QR code
    const qrDiv = document.getElementById('qrcode');
    qrDiv.innerHTML = '';
    QRCode.toCanvas(code, { width: 150 }, function (error, canvas) {
        if(error) console.error(error);
        qrDiv.appendChild(canvas);
    });

    // Préparer texte WhatsApp
    const text = `Produit: ${name}\nCode: ${code}\n(voir QR code ci-joint)`;

    // Ouvrir WhatsApp avec texte prérempli
    const whatsappUrl = `https://api.whatsapp.com/send?text=${encodeURIComponent(text)}`;
    window.open(whatsappUrl, '_blank');
}
</script>

</body>
</html>