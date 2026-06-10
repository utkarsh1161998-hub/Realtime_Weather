import requests

def get_realtime_weather(city_name, api_key):
    # Base URL for OpenWeatherMap Current Weather API
    base_url = "https://api.openweathermap.org/data/2.5/weather"
    
    # Passing parameters natively via requests handles URL encoding automatically
    query_parameters = {
        "q": city_name,
        "appid": api_key,
        "units": "metric"  # Fetches temperature in Celsius directly
    }
    
    try:
        response = requests.get(base_url, params=query_parameters, timeout=5)
        
        # Throws an HTTPError if the response code indicates an issue (e.g., 404 or 401)
        response.raise_for_status()
        
        # Parse response payload
        weather_data = response.json()
        
        # Extract specific data metrics
        city = weather_data["name"]
        country = weather_data["sys"]["country"]
        temp_c = weather_data["main"]["temp"]
        feels_like_c = weather_data["main"]["feels_like"]
        humidity = weather_data["main"]["humidity"]
        wind_speed = weather_data["wind"]["speed"]
        condition = weather_data["weather"][0]["description"]
        
        # Optional: Convert Celsius to Fahrenheit 
        temp_f = (temp_c * 9/5) + 32
        feels_like_f = (feels_like_c * 9/5) + 32

        # Display formatted output
        print(f"\n--- Real-Time Weather for {city}, {country} ---")
        print(f"Condition:    {condition.capitalize()}")
        print(f"Temperature:  {temp_c}°C ({temp_f:.1f}°F)")
        print(f"Feels Like:   {feels_like_c}°C ({feels_like_f:.1f}°F)")
        print(f"Humidity:     {humidity}%")
        print(f"Wind Speed:   {wind_speed} m/s")
        print("-" * 38)

    except requests.exceptions.HTTPError as http_err:
        if response.status_code == 401:
            print("Error: Invalid API Key. Please verify your token.")
        elif response.status_code == 404:
            print(f"Error: The city '{city_name}' could not be found.")
        else:
            print(f"HTTP Error occurred: {http_err}")
            
    except requests.exceptions.ConnectionError:
        print("Error: Failed to connect to the server. Check your internet connection.")
        
    except requests.exceptions.Timeout:
        print("Error: The request timed out. Try again later.")
        
    except Exception as err:
        print(f"An unexpected error occurred: {err}")

# --- EXECUTION BLOCK ---
if __name__ == "__main__":
    # Replace with your actual 32-character OpenWeatherMap API Key
    MY_API_KEY = "your_actual_api_key_here" 
    
    target_city = input("Enter a city name: ").strip()
    
    if MY_API_KEY == "your_actual_api_key_here":
        print("\n[!] Please replace the placeholder API key with your actual OpenWeatherMap key.")
    elif not target_city:
        print("City name cannot be blank.")
    else:
        get_realtime_weather(target_city, MY_API_KEY)
