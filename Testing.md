### Testing

#### Ejecutar las pruebas
Para ejecutar todas las pruebas del proyecto:
```bash
php artisan test
```

Para ejecutar pruebas específicas:
```bash
php artisan test --filter NombreDeLaPrueba
```

Por ejemplo:
```bash
php artisan test --filter test_store_product
```

o un set de pruebas:
```bash
php artisan test --filter ProductControllerTest
```