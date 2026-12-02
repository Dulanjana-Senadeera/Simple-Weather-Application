<?php
header("Access-Control-Allow-Origin:*");
header( "Content-Type:application/json" );

$servername="mi-linux.wlv.ac.uk";
$username="2427782";
$password="79042a";
$dbname="db2427782";
$apiKey='f9a753bb438dd6951fa750affe06a93d';

//Create connection
$conn =new mysqli($servername,$username,$password,$dbname);

//Check connection
if ($conn->connect_error){
    die(json_encode(["error" =>"Connection failed:".$conn->connect_error]));
}

function getWeatherData($city )
{
    global $conn,$apiKey;

    //Check for cached data
    $stmt =$conn->prepare("SELECT * FROM weather_data WHERE city_name=? AND last_updated > NOW()-INTERVAL 10 MINUTE");
    $stmt->bind_param("s",$city);
    $stmt->execute() ;
    $result =$stmt->get_result();

    if ($result->num_rows >0){
        //Return cached data
        return $result->fetch_assoc();
    } else{
        //Fetch new data from OpenWeatherMap API
        $url="https://api.openweathermap.org/data/2.5/weather?q={$city}&appid={$apiKey}&units=metric";
        $response=file_get_contents($url);
        if ($response ===false){
            return null; //Handle API request failure
        }
        $data =json_decode($response,true);

        if ($data['cod'] ==200){
            //Insert new data into the database
            $temperature =$data['main']['temp'];
            $humidity =$data['main']['humidity'];
            $wind_speed =$data['wind']['speed'];
            $pressure =$data['main']['pressure'];

            $stmt =$conn->prepare("INSERT INTO weather_data(city_name,temperature,humidity,wind_speed, pressure,last_updated) VALUES(?,?,?,?, ?,NOW())");
            $stmt->bind_param("sdddd",$city,$temperature,$humidity,$wind_speed,$pressure);
            $stmt-> execute();

            return [
                'city_name'=>$city,
                'temperature'=>$temperature,
                'humidity'=>$humidity,
                'wind_speed'=>$wind_speed,
                'pressure'=>$pressure
            ];
        } else{
            error_log("API Error: ".json_encode($data));
            return null; //City not found
        }
    }
}

if (isset($_GET['city'])){
    $city =$_GET['city'];
    $weatherData =getWeatherData($city);
    echo json_encode($weatherData);
} else{
    echo json_encode(["error"=>"No city provided"]);
}

$conn->close();
