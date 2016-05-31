$response = new ResourceResponse($out);
        $response->addCacheableDependency(\Drupal::currentUser());
        return $response;

donde $out es el retorno del rest