[HttpPost]
  public IActionResult Post([FromBody] CreateClientRequest createClientRequest) // on interroge le request body
  {
      var client = new Client
      {
          Age = createClientRequest.Age,
          Nom = createClientRequest.Nom,
      };

      var id = clientDbRepository.Create(client);
      try
      {
          return Created($"Clients/{id}", client );
      }
      catch (EntityNotFoundException ex)
      {
          _logger.LogWarning(ex, ex.Message); 
          return NotFound("client create not found");
      }
      catch (Exception ex)
      {
          /* a remplacer tous les catch Exception par la gestion globale des exceptions,
           https://www.milanjovanovic.tech/blog/global-error-handling-in-aspnetcore-8 */
          _logger.LogError(ex, ex.Message);
          return StatusCode(500);
      }

  }