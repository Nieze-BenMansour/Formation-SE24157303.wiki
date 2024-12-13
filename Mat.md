```CSharp
try
{
    using (var _httpClient = new HttpClient())
    {
        // Remplacez l'URL par l'URL réelle de votre API.
        string apiUrl = "https://localhost:7152/api/Clients";
        HttpResponseMessage response = await _httpClient.GetAsync(apiUrl);

        if (response.IsSuccessStatusCode)
        {
            string jsonResponse = await response.Content.ReadAsStringAsync();
            var clients = JsonSerializer.Deserialize<List<GetClientResponse>>(jsonResponse);

            // Mise à jour de la ListBox.
            ClientsListBox.ItemsSource = clients;
        }
        else
        {
            MessageBox.Show($"Erreur lors de l'appel HTTP: {response.StatusCode}", "Erreur", MessageBoxButton.OK, MessageBoxImage.Error);
        }
    }
}
catch (Exception ex)
{
    MessageBox.Show($"Exception: {ex.Message}", "Erreur", MessageBoxButton.OK, MessageBoxImage.Error);
}
```