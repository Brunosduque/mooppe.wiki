<!DOCTYPE html>
<html>
<head>
  <title>Mooppe</title>
  <style>
  body {
    font-family: Arial, sans-serif;
    background-color: #000000; /* Fundo preto */
    margin: 0;
    padding: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    color: #ffffff; /* Texto branco */
  }
  #container {
    background-color: #333333; /* Fundo cinza escuro */
    border-radius: 8px;
    box-shadow: 0 0 10px rgba(255, 255, 255, 0.1); /* Sombra branca */
    padding: 20px;
    width: 400px;
  }
  h1 {
    color: #ffffff; /* Título branco */
    margin-top: 0;
    text-align: center;
  }
  label {
    display: block;
    font-weight: bold;
    margin-bottom: 5px;
    color: #ffffff; /* Texto branco */
  }
  input[type="text"] {
    width: 100%;
    padding: 10px;
    margin-bottom: 15px;
    border: 1px solid #dddddd;
    border-radius: 4px;
  }
  .btn-container {
    display: flex;
    justify-content: space-between;
  }
  .btn-container button {
    flex: 1;
    margin: 0 5px;
    background-color: #007bff; /* Botões azuis */
    border: none;
    border-radius: 4px;
    color: white;
    cursor: pointer;
    padding: 10px 20px;
    width: 100%;
  }
  .btn-container button:hover {
    background-color: #0056b3;
  }
  #map {
    height: 300px;
  }
  #preco {
    text-align: center;
    margin-top: 10px;
    font-size: 18px;
  }
</style>
  
</head>
<body>
  <div id="container">
    <h1>Mooppe</h1>
    <h2>Você escolhe seu preço</h2>
    <label for="startInput">Ponto de partida:</label>
    <input id="startInput" type="text" placeholder="Digite o ponto de partida">
    <label for="endInput">Ponto de destino:</label>
    <input id="endInput" type="text" placeholder="Digite o ponto de destino">
    <div class="btn-container">
      <button onclick="calcularRota()">Calcular Rota</button>
    </div>
    <div id="map"></div>
    <p id="preco">Preço estimado: Aguardando rota...</p>
  </div>

  <script type="text/javascript">
    var map;
    var geocoder;
    var directionsService;
    var directionsRenderer;
    var placesService;

    function initMap() {
      map = new google.maps.Map(document.getElementById('map'), {
        zoom: 7,
        center: {lat: -23.550520, lng: -46.633308}
      });
      geocoder = new google.maps.Geocoder();
      directionsService = new google.maps.DirectionsService();
      directionsRenderer = new google.maps.DirectionsRenderer();
      directionsRenderer.setMap(map);
      placesService = new google.maps.places.PlacesService(map);

      initAutocomplete(); // Chama a função de autocompletar aqui
    }

    function calcularRota() {
      var start = document.getElementById('startInput').value;
      var end = document.getElementById('endInput').value;

      var request = {
        origin: start,
        destination: end,
        travelMode: 'DRIVING'
      };

      directionsService.route(request, function(result, status) {
        if (status === 'OK') {
          directionsRenderer.setDirections(result);
          calcularPreco(result.routes[0].legs);
        } else {
          alert('Não foi possível calcular a rota.');
        }
      });
    }

    function calcularPreco(legs) {
      var distanciaTotal = 0;
      var tempoTotal = 0;

      for (var i = 0; i < legs.length; i++) {
        distanciaTotal += legs[i].distance.value / 1000; // em quilômetros
        tempoTotal += legs[i].duration.value / 3600; // em horas
      }

      // Algoritmo de precificação (exemplo)
      var precoPorKm = 2;
      var precoPorHora = 30;
      var precoTotal = (distanciaTotal * precoPorKm) + (tempoTotal * precoPorHora);

      document.getElementById('preco').innerHTML = 'Preço estimado: R$ ' + precoTotal.toFixed(2);
    }

    function initAutocomplete() {
      var startInput = document.getElementById('startInput');
      var endInput = document.getElementById('endInput');

      var autocompleteStart = new google.maps.places.Autocomplete(startInput);
      var autocompleteEnd = new google.maps.places.Autocomplete(endInput);

      autocompleteStart.setFields(['place_id', 'formatted_address']);
      autocompleteEnd.setFields(['place_id', 'formatted_address']);
    }
  </script>
  <script async defer src="https://maps.googleapis.com/maps/api/js?key=AIzaSyDya9mCaf79cKJ0l6BD7cVSMzJGt8144kA&libraries=places&callback=initMap"></script>
</body>
</html>
