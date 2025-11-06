# Guía de Implementación: Monitoreo de Uso de Memoria con MongoDB

## Requisitos Previos
- .NET 8.0 SDK o superior
- MongoDB Server (local o remoto)
- Paquetes NuGet requeridos:
  - `MongoDB.Driver`
  - `Microsoft.Extensions.Hosting`
  - `Microsoft.Extensions.Logging`
  - `Microsoft.Extensions.Options.ConfigurationExtensions`
  - `Microsoft.AspNetCore.Diagnostics.HealthChecks`

## Estructura del Proyecto

```
src/
├── DDDExample.API/
│   ├── Controllers/
│   │   └── MetricsController.cs
│   ├── HealthChecks/
│   │   └── MemoryHealthCheck.cs
│   └── Program.cs
├── DDDExample.Application/
│   └── Services/
│       └── MemoryMetricsService.cs
├── Domain/
│   ├── Models/
│   │   └── MemoryMetric.cs
│   └── Repositories/
│       └── IMemoryMetricsRepository.cs
└── Infrastructure/
    └── Persistence/
        └── MongoDB/
            ├── Repositories/
            │   └── MemoryMetricsRepository.cs
            └── MongoDBContext.cs
```

## Configuración Inicial

1. **Configuración en `appsettings.json`**

```json
{
  "MongoDBSettings": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "DDDExampleDB"
  },
  "MemoryMetrics": {
    "CollectionIntervalSeconds": 30,
    "WarningThresholdMB": 500,
    "CriticalThresholdMB": 800
  }
}
```

2. **Modelo de Datos** (`Domain/Models/MemoryMetric.cs`):

```csharp
using MongoDB.Bson;
using MongoDB.Bson.Serialization.Attributes;

namespace DDDExample.Domain.Models;

public class MemoryMetric
{
    [BsonId]
    [BsonRepresentation(BsonType.ObjectId)]
    public string? Id { get; set; }
    
    public double ProcessMemoryMB { get; set; }
    public double GCMemoryMB { get; set; }
    public double CpuUsage { get; set; }
    public string Status { get; set; } = string.Empty;
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}
```

3. **Interfaz del Repositorio** (`Domain/Repositories/IMemoryMetricsRepository.cs`):

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using DDDExample.Domain.Models;

namespace DDDExample.Domain.Repositories
{
    public interface IMemoryMetricsRepository
    {
        Task AddAsync(MemoryMetric metric);
        Task<IEnumerable<MemoryMetric>> GetRecentMetricsAsync(int limit = 100);
    }
}
```

## Implementación del Servicio

1. **Servicio de Métricas** (`Application/Services/MemoryMetricsService.cs`):

```csharp
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;
using DDDExample.Domain.Models;
using DDDExample.Domain.Repositories;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;

namespace DDDExample.Application.Services
{
    public class MemoryMetricsService : BackgroundService
    {
        private readonly ILogger<MemoryMetricsService> _logger;
        private readonly MemoryMetricsSettings _settings;
        private readonly IMemoryMetricsRepository _metricsRepository;
        private readonly PerformanceCounter _cpuCounter;

        public MemoryMetricsService(
            ILogger<MemoryMetricsService> logger,
            IOptions<MemoryMetricsSettings> settings,
            IMemoryMetricsRepository metricsRepository)
        {
            _logger = logger;
            _settings = settings.Value;
            _metricsRepository = metricsRepository;
            _cpuCounter = new PerformanceCounter("Processor", "% Processor Time", "_Total");
        }

        protected override async Task ExecuteAsync(CancellationToken stoppingToken)
        {
            _logger.LogInformation("Servicio de métricas de memoria iniciado");

            while (!stoppingToken.IsCancellationRequested)
            {
                try
                {
                    var process = Process.GetCurrentProcess();
                    var memoryMB = process.WorkingSet64 / 1024.0 / 1024.0;
                    var gcMemory = GC.GetTotalMemory(forceFullCollection: false) / 1024.0 / 1024.0;
                    var cpuUsage = await GetCpuUsage();

                    var status = memoryMB >= _settings.CriticalThresholdMB 
                        ? "Critical" 
                        : memoryMB >= _settings.WarningThresholdMB 
                            ? "Warning" 
                            : "Normal";

                    _logger.LogInformation(
                        "Uso de memoria - Proceso: {ProcessMemory} MB, GC: {GCMemory} MB, CPU: {CpuUsage}%, Status: {Status}",
                        memoryMB,
                        gcMemory,
                        cpuUsage,
                        status);

                    await _metricsRepository.AddAsync(new MemoryMetric
                    {
                        ProcessMemoryMB = memoryMB,
                        GCMemoryMB = gcMemory,
                        CpuUsage = cpuUsage,
                        Status = status
                    });
                }
                catch (Exception ex)
                {
                    _logger.LogError(ex, "Error al recolectar métricas de memoria");
                }

                await Task.Delay(TimeSpan.FromSeconds(_settings.CollectionIntervalSeconds), stoppingToken);
            }
        }

        private async Task<float> GetCpuUsage()
        {
            _cpuCounter.NextValue();
            await Task.Delay(500);
            return _cpuCounter.NextValue();
        }
    }
}
```

## Configuración en Program.cs

```csharp
// Configuración de MongoDB
builder.Services.Configure<MongoDbSettings>(
    builder.Configuration.GetSection("MongoDBSettings"));

// Repositorios
builder.Services.AddSingleton<IMemoryMetricsRepository, MemoryMetricsRepository>();

// Servicios
builder.Services.Configure<MemoryMetricsSettings>(
    builder.Configuration.GetSection("MemoryMetrics"));
builder.Services.AddHostedService<MemoryMetricsService>();

// Health Checks
builder.Services.AddHealthChecks()
    .AddCheck<MemoryHealthCheck>("memory_check");

// Configuración de Swagger
// ... (configuración existente)

// Mapeo de controladores
app.MapControllers();

// Endpoints de salud
app.MapHealthChecks("/health", new HealthCheckOptions
{
    Predicate = _ => true,
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

app.MapHealthChecks("/health/memory", new HealthCheckOptions
{
    Predicate = (check) => check.Name == "memory_check"
});
```

## Endpoints Disponibles

1. **Obtener métricas recientes**
   ```
   GET /api/metrics/memory
   ```
   
   **Respuesta**:
   ```json
   [
     {
       "id": "615d1f9e8c9d8e5a8c8b4567",
       "processMemoryMB": 85.4,
       "gcMemoryMB": 4.2,
       "cpuUsage": 2.5,
       "status": "Normal",
       "timestamp": "2025-11-06T16:45:30.123Z"
     }
   ]
   ```

2. **Obtener estadísticas**
   ```
   GET /api/metrics/memory/stats
   ```
   
   **Respuesta**:
   ```json
   {
     "averageMemoryMB": 85.4,
     "maxMemoryMB": 90.2,
     "minMemoryMB": 80.1,
     "warningCount": 2,
     "criticalCount": 0,
     "totalSamples": 10
   }
   ```

3. **Verificar salud de la memoria**
   ```
   GET /health/memory
   ```
   
   **Respuesta (saludable)**:
   ```json
   {
     "status": "Healthy",
     "duration": "00:00:00.1005000"
   }
   ```

## Monitoreo y Alertas

Puedes configurar alertas basadas en los umbrales definidos:

- **Advertencia (Warning)**: 500 MB
- **Crítico (Critical)**: 800 MB

## Solución de Problemas

1. **No se pueden conectar a MongoDB**
   - Verifica que el servicio de MongoDB esté en ejecución
   - Comprueba la cadena de conexión en `appsettings.json`
   - Asegúrate de que el puerto 27017 esté accesible

2. **Rendimiento lento**
   - Aumenta el intervalo de recolección en la configuración
   - Considera implementar paginación para consultas de métricas históricas
   - Revisa los índices en MongoDB para optimizar las consultas

## Próximos Pasos

1. Implementar autenticación para los endpoints de métricas
2. Agregar más métricas del sistema (disco, red, etc.)
3. Configurar alertas automáticas para umbrales críticos
4. Implementar limpieza automática de métricas antiguas

## Notas de Rendimiento

- El servicio se ejecuta en segundo plano con un intervalo configurable (por defecto 30 segundos)
- Usa `GC.GetTotalMemory(false)` para evitar pausas en la recolección de basura
- Las métricas se almacenan en MongoDB con marca de tiempo para análisis históricos
- Se recomienda implementar índices en MongoDB para consultas eficientes

## Seguridad

- Los endpoints de métricas deben estar protegidos en entornos de producción
- Considera implementar autenticación y autorización para acceder a los datos de monitoreo
- Limita el acceso a los endpoints de salud según sea necesario