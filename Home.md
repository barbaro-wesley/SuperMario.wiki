<h1 align="center">Localização em Tempo Real👋</h1>

###

<h3 align="left">Descrição da Funcionalidade</h3>

###

<p align="left">Esta funcionalidade utiliza a API do Google Maps para obter a localização atual do usuário e exibir cafeterias que estão próximas. Isso é util para usuarios que desejam encontrar rapidamente cafeterias ao seu redor.</p>

###

<h3 align="left">🛠 Detalhes Tecnicos</h3>

###

<h5 align="left">Aqui esta uma preve descrição de como implementar a API do maps em seu projeto.!!</h5>

###

<h5 align="left">Pré-requisitos !!<br>-> Node.js instalado<br>-> Usar o EXPO ou React Native CLI instalado</h5>

###
<p align="left">Passo 1 : Criar um projeto React Native(Usaremos o Expo)<br>`npx create-expo-app nome-do-seu-projeto`</p>
<p align="left">Passo 2: Instalar Dependências do Google Maps<br>`npx expo install react-native-maps`</p>
<p align="left">Passo 3: Obter a Chave da API do Google Maps<br>Acesse o Google Cloud Console.<br>Crie um novo projeto (ou selecione um projeto existente).<br>No menu de navegação, vá para API e Serviços > Biblioteca.<br>Pesquise por Google Maps SDK for Android e Google Maps JavaScript API e ative ambas.<br>Vá para Credenciais e clique em Criar credenciais > Chave da API.<br>Copie a Chave da API.</p>

###

<p align="left">Passo 4: Configurar Permissões no app.json<br>Abra o arquivo app.json e adicione as permissões necessárias para Android:<br><br>json `{
  "expo": {
    "name": "my-google-maps-app",
    "slug": "my-google-maps-app",
    "android": {
      "config": {
        "googleMaps": {
          "apiKey": "SUA_CHAVE_API"
        }
      },
      "permissions": ["ACCESS_FINE_LOCATION", "ACCESS_COARSE_LOCATION"]
    }
  }
}`</p>

###
<p align="left">Passo 5: Implementar o Google Maps no Projeto <br>`import React, { useEffect, useState } from 'react';<br>import { StyleSheet, View, Dimensions } from 'react-native';<br>import MapView, { Marker } from 'react-native-maps';<br>import * as Location from 'expo-location';<br><br>export default function App() {<br>  const [location, setLocation] = useState(null);<br><br>  useEffect(() => {<br>    (async () => {<br>      let { status } = await Location.requestForegroundPermissionsAsync();<br>      if (status !== 'granted') {<br>        console.log('Permissão de localização negada');<br>        return;<br>      }<br>      <br>      let currentLocation = await Location.getCurrentPositionAsync({});<br>      setLocation(currentLocation.coords);<br>    })();<br>  }, []);<br><br>  return (<br>    <View style={styles.container}><br>      {location ? (<br>        <MapView<br>          style={styles.map}<br>          initialRegion={{<br>            latitude: location.latitude,<br>            longitude: location.longitude,<br>            latitudeDelta: 0.0922,<br>            longitudeDelta: 0.0421,<br>          }}<br>        ><br>          <Marker<br>            coordinate={{ latitude: location.latitude, longitude: location.longitude }}<br>            title="Minha localização"<br>          /><br>        </MapView><br>      ) : null}<br>    </View><br>  );<br>}<br><br>const styles = StyleSheet.create({<br>  container: {<br>    flex: 1,<br>    backgroundColor: '#fff',<br>    alignItems: 'center',<br>    justifyContent: 'center',<br>  },<br>  map: {<br>    width: Dimensions.get('window').width,<br>    height: Dimensions.get('window').height,<br>  },<br>});`</p>
<p align="left">Passo 6: Executar o Projeto<br>`npx expo start`</p>



