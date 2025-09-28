
<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ayam Bismi</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #ffe6f0; /* pink muda */
      display: flex;
      justify-content: center;
      align-items: flex-start;
      padding-top: 30px;
      min-height: 100vh;
    }

    .container {
      width: 90%;
      max-width: 400px;
      display: flex;
      flex-direction: column;
      gap: 20px;
      align-items: center;
    }

    /* Kotak utama */
    .main-box {
      width: 100%;
      background-color: #32cd32; /* hijau */
      color: white;
      font-size: 24px;
      font-weight: bold;
      text-align: center;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
    }

    /* Butang pilihan */
    .option {
      width: 100%;
      padding: 20px;
      font-size: 20px;
      color: white;
      text-decoration: none;
      border-radius: 12px;
      background-color: #ff69b4; /* pink terang */
      text-align: center;
      box-shadow: 0 4px 8px rgba(0,0,0,0.2);
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .option:hover {
      transform: translateY(-3px);
      box-shadow: 0 6px 12px rgba(0,0,0,0.3);
    }
  </style>
</head>
<body>

  <div class="container">
    <div class="main-box">
      RAKAN NIAGA AYAM BISMI
    </div>

    <a class="option" href="https://wa.me/60138782833?text=Hai..saya%20nak%20order%20Ayam%20Bismi" target="_blank">
      WhatsApp Kami
    </a>

    <a class="option" href="https://maps.app.goo.gl/DnFW9FjvLPFpaXND6?g_st=aw" target="_blank">
      Lokasi Kedai
    </a>
  </div>

</body>
</html>