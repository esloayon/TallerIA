# Especificación Técnica: Sistema de Estimación de Costos de Desarrollo de Software

## 1. Resumen Ejecutivo

Sistema web PWA para estimar tiempos y costos de desarrollo de soluciones informáticas mediante IA generativa, análisis de historial de proyectos y métricas de desarrollo.

---

## 2. Stack Tecnológico

- **Framework Frontend/Backend**: Next.js 14+ (App Router)
- **Base de Datos**: Supabase (PostgreSQL)
- **Servicio de IA**: OpenRouter (acceso a múltiples LLMs)
- **Despliegue**: Vercel
- **Autenticación**: Supabase Auth
- **Almacenamiento**: Supabase Storage (para PDFs)
- **Estilos**: Tailwind CSS
- **Gráficos**: Recharts o Chart.js

---

## 3. Arquitectura del Sistema

### 3.1 Capas de la Aplicación

```
┌─────────────────────────────────────────┐
│         Frontend (Next.js)              │
│  - UI/Chat Interface                    │
│  - Dashboards y Reportes                │
│  - Gestión de Proyectos                 │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│      API Routes (Next.js API)           │
│  - Endpoints REST                       │
│  - Lógica de negocio                    │
│  - Procesamiento de PDFs                │
└─────────────────────────────────────────┘
                    ↓
┌──────────────────┬──────────────────────┐
│   OpenRouter API │   Supabase           │
│  - Análisis IA   │  - PostgreSQL        │
│  - Chat LLM      │  - Storage           │
│  - Extracción    │  - Auth              │
└──────────────────┴──────────────────────┘
```

---

## 4. Módulos del Sistema

### 4.1 Módulo de Chat con IA

**Función**: Interfaz conversacional para analizar especificaciones de proyectos mediante LLM.

**Características**:
- Upload de PDF con especificaciones técnicas
- Chat interactivo con modelo LLM (via OpenRouter)
- Extracción automática de información del PDF
- Análisis de requerimientos técnicos
- Identificación de módulos y funcionalidades

**Componentes Técnicos**:
- `/app/chat/page.tsx` - UI del chat
- `/app/api/chat/route.ts` - Endpoint para OpenRouter
- `/lib/pdf-parser.ts` - Extracción de texto de PDFs
- `/lib/openrouter.ts` - Cliente de OpenRouter

**Flujo**:
1. Usuario sube PDF con especificaciones
2. Sistema extrae texto del PDF
3. Se envía contexto + pregunta a OpenRouter
4. LLM analiza y estructura información
5. Sistema parsea respuesta estructurada (JSON)
6. Se presenta análisis en interfaz

**Mejoras Propuestas**:
- Soporte para múltiples archivos (PDF, DOCX, TXT)
- Templates de prompts optimizados por tipo de proyecto
- Cache de análisis previos similares
- Modo de refinamiento iterativo del análisis

---

### 4.2 Módulo de Perfiles y Especialistas

**Función**: Determinar perfiles técnicos necesarios y costos de mercado.

**Características**:
- Base de datos de perfiles (Junior, Semi-Senior, Senior)
- Catálogo de tecnologías y frameworks
- Tarifas por hora (nacional/internacional)
- Matching automático perfil-requerimientos

**Estructura de Datos**:

```typescript
// Tabla: specialist_profiles
{
  id: uuid
  level: 'junior' | 'semi-senior' | 'senior'
  technology: string
  hourly_rate_local: number
  hourly_rate_international: number
  skills: string[]
  experience_years: number
  updated_at: timestamp
}
```

**Componentes Técnicos**:
- `/app/specialists/page.tsx` - CRUD de perfiles
- `/app/api/specialists/route.ts` - Gestión de perfiles
- `/lib/rate-calculator.ts` - Cálculo de tarifas

**Mejoras Propuestas**:
- Integración con APIs de datos salariales (Glassdoor, PayScale)
- Actualización automática de tarifas por región
- Perfiles personalizados por empresa
- Matriz de habilidades vs tecnologías

---

### 4.3 Módulo de Historial de Proyectos

**Función**: Registrar proyectos completados para mejorar estimaciones.

**Características**:
- Registro de proyectos desarrollados
- Métricas por proyecto (líneas de código, tiempo, complejidad)
- Asignación de desarrolladores a proyectos
- Tecnologías utilizadas
- Desglose por módulos

**Estructura de Datos**:

```typescript
// Tabla: projects
{
  id: uuid
  name: string
  description: text
  start_date: date
  end_date: date
  total_hours: number
  lines_of_code: number
  complexity_level: 1-10
  technologies: string[]
  modules: json
  team_size: number
  cost: number
}

// Tabla: project_modules
{
  id: uuid
  project_id: uuid
  name: string
  description: text
  hours_spent: number
  lines_of_code: number
  complexity: 1-10
  developer_id: uuid
}

// Tabla: developers
{
  id: uuid
  name: string
  level: string
  skills: string[]
  projects_completed: number
  total_hours: number
  specializations: string[]
}
```

**Componentes Técnicos**:
- `/app/projects/page.tsx` - Listado de proyectos
- `/app/projects/[id]/page.tsx` - Detalle y edición
- `/app/api/projects/route.ts` - CRUD proyectos
- `/lib/metrics-analyzer.ts` - Análisis de métricas

**Mejoras Propuestas**:
- Dashboard de métricas históricas
- Análisis de productividad por desarrollador
- Identificación de patrones de desarrollo
- Comparativas entre proyectos similares

---

### 4.4 Módulo de Estimación de Costos

**Función**: Generar estimaciones precisas usando múltiples metodologías.

**Características**:
- Selección de modelo de estimación
- Análisis paramétrico basado en histórico
- Cálculo de esfuerzo en horas-hombre
- Estimación por módulo y total
- Factores de ajuste (complejidad, tecnología, equipo)

**Modelos de Estimación Implementados**:

1. **Estimación Análoga**
   - Busca proyectos similares en historial
   - Ajusta por diferencias de alcance
   
2. **Estimación Paramétrica**
   - Calcula métricas: horas/línea, horas/función
   - Aplica fórmulas basadas en datos históricos
   
3. **Estimación de Tres Puntos**
   - Escenario optimista, probable, pesimista
   - Cálculo: (O + 4P + Pe) / 6

4. **Estimación con IA**
   - LLM analiza requerimientos
   - Compara con base de conocimiento
   - Genera estimación razonada

**Componentes Técnicos**:
- `/app/estimation/page.tsx` - Wizard de estimación
- `/app/api/estimate/route.ts` - Motor de cálculo
- `/lib/estimation-models.ts` - Implementación de modelos
- `/lib/ai-estimator.ts` - Estimación con OpenRouter

**Algoritmo de Estimación**:

```typescript
// Pseudocódigo
function estimateProject(specifications, model) {
  // 1. Análisis con IA
  const analysis = await analyzeWithAI(specifications)
  
  // 2. Búsqueda de proyectos similares
  const similar = await findSimilarProjects(analysis)
  
  // 3. Cálculo base
  let baseEstimate = calculateBaseEstimate(analysis, model)
  
  // 4. Ajustes por factores
  baseEstimate *= complexityFactor(analysis.complexity)
  baseEstimate *= technologyFactor(analysis.technologies)
  baseEstimate *= teamFactor(analysis.team_experience)
  
  // 5. Validación con histórico
  const validation = validateWithHistory(baseEstimate, similar)
  
  // 6. Generación de rangos
  return {
    optimistic: baseEstimate * 0.8,
    probable: baseEstimate,
    pessimistic: baseEstimate * 1.3,
    modules: calculateModuleEstimates(analysis.modules)
  }
}
```

**Mejoras Propuestas**:
- Machine Learning para ajuste de pesos (opcional futuro)
- Simulaciones Monte Carlo para rangos de confianza
- Ajuste automático por sector/industria
- Consideración de riesgos del proyecto

---

### 4.5 Módulo de Aprendizaje y Retroalimentación

**Función**: Mejorar estimaciones basándose en resultados reales.

**Características**:
- Registro de esfuerzo real vs estimado
- Cálculo de desviaciones
- Ajuste de parámetros de estimación
- Métricas de precisión del sistema

**Estructura de Datos**:

```typescript
// Tabla: estimation_feedback
{
  id: uuid
  estimation_id: uuid
  estimated_hours: number
  actual_hours: number
  deviation_percentage: number
  deviation_reasons: text[]
  modules_feedback: json
  created_at: timestamp
}

// Tabla: estimation_accuracy
{
  id: uuid
  period: string
  total_estimations: number
  avg_deviation: number
  accuracy_score: number
  model_used: string
}
```

**Componentes Técnicos**:
- `/app/feedback/page.tsx` - Formulario de retroalimentación
- `/app/api/feedback/route.ts` - Registro de feedback
- `/lib/learning-engine.ts` - Ajuste de parámetros

**Algoritmo de Ajuste**:

```typescript
function adjustEstimationParameters(feedback) {
  // Calcular factor de corrección
  const correctionFactor = feedback.actual / feedback.estimated
  
  // Actualizar pesos por tecnología
  updateTechnologyWeights(feedback.technologies, correctionFactor)
  
  // Actualizar pesos por complejidad
  updateComplexityWeights(feedback.complexity, correctionFactor)
  
  // Recalcular métricas globales
  recalculateGlobalMetrics()
}
```

**Mejoras Propuestas**:
- Dashboard de evolución de precisión
- Alertas de desviaciones significativas
- Análisis de causas raíz de desviaciones
- Recomendaciones automáticas de mejora

---

### 4.6 Módulo de Costos Adicionales

**Función**: Incorporar costos operativos y servicios externos.

**Características**:
- Catálogo de servicios recurrentes
- Cálculo de costos de infraestructura
- Costos de servicios de IA (OpenRouter, etc.)
- Licencias y herramientas
- Hosting y servicios cloud

**Estructura de Datos**:

```typescript
// Tabla: additional_costs
{
  id: uuid
  category: string // 'hosting', 'ai_services', 'licenses', 'tools'
  service_name: string
  cost_type: 'monthly' | 'annual' | 'per_use'
  cost_amount: number
  currency: string
  provider: string
  description: text
}

// Tabla: project_additional_costs
{
  id: uuid
  project_id: uuid
  cost_id: uuid
  quantity: number
  duration_months: number
  total_cost: number
}
```

**Componentes Técnicos**:
- `/app/costs/page.tsx` - Gestión de costos
- `/app/api/costs/route.ts` - CRUD de costos
- `/lib/cost-calculator.ts` - Cálculos de costos totales

**Categorías de Costos**:
- **Hosting**: Vercel, AWS, Azure, etc.
- **Servicios IA**: OpenRouter, API credits
- **Bases de Datos**: Supabase, MongoDB Atlas
- **Herramientas**: GitHub, Jira, Figma
- **Licencias**: Software, frameworks premium
- **CDN/Storage**: Cloudflare, S3

**Mejoras Propuestas**:
- Integración con APIs de proveedores para precios actualizados
- Calculadora de ROI
- Comparador de proveedores
- Alertas de costos proyectados vs reales

---

### 4.7 Módulo de Información de Mercado

**Función**: Acceder a datos externos para estimaciones más precisas.

**Características**:
- Integración con APIs de tarifas de mercado
- Consulta de tipo de cambio en tiempo real
- Benchmarks de industria
- Índices de costo de vida por región

**Integraciones Propuestas**:

1. **Tarifas de Mercado**
   - Glassdoor API
   - Salary.com
   - PayScale API
   
2. **Tipo de Cambio**
   - ExchangeRate-API
   - Fixer.io
   - API Banco de México
   
3. **Benchmarks**
   - Stack Overflow Developer Survey
   - GitHub Octoverse
   - Jetbrains Developer Survey

**Componentes Técnicos**:
- `/app/api/market-data/route.ts` - Proxy para APIs externas
- `/lib/market-integrations.ts` - Clientes de APIs
- `/lib/cache-manager.ts` - Cache de datos externos

**Mejoras Propuestas**:
- Cache inteligente con TTL por tipo de dato
- Fallback a datos históricos si APIs fallan
- Dashboard de tendencias de mercado
- Alertas de cambios significativos en tarifas

---

### 4.8 Módulo de Reportes

**Función**: Generar documentación completa de estimaciones.

**Características**:
- Generación de PDFs profesionales
- Exportación a Excel/CSV
- Plantillas personalizables
- Gráficos y visualizaciones

**Estructura del Reporte**:

1. **Resumen Ejecutivo**
   - Proyecto y alcance
   - Costo total
   - Tiempo estimado
   - Fecha de entrega proyectada

2. **Alcance de Desarrollo**
   - Descripción general
   - Objetivos del proyecto
   - Funcionalidades principales
   - Exclusiones

3. **Arquitectura del Sistema**
   - Stack tecnológico
   - Diagrama de arquitectura
   - Infraestructura requerida
   - Integraciones

4. **Especialistas Requeridos**
   - Tabla de perfiles
   - Horas por perfil
   - Costo por perfil
   - Disponibilidad

5. **Esfuerzo en Horas-Hombre**
   - Total HH
   - Desglose por fase
   - Desglose por módulo
   - Cronograma

6. **Costos de Desarrollo**
   - Costo total
   - Desglose por concepto
   - Costos adicionales
   - Condiciones de pago

7. **Desglose por Módulo**
   - Tabla detallada
   - HH por módulo
   - Costo por módulo
   - Complejidad

8. **Supuestos y Restricciones**
   - Supuestos técnicos
   - Riesgos identificados
   - Dependencias externas

9. **Métricas y KPIs**
   - Líneas de código estimadas
   - Índices de productividad
   - Métricas de calidad

**Componentes Técnicos**:
- `/app/reports/[id]/page.tsx` - Vista de reporte
- `/app/api/reports/generate/route.ts` - Generación PDF
- `/lib/report-generator.ts` - Motor de reportes
- `/lib/pdf-generator.ts` - Generación de PDFs (react-pdf o puppeteer)

**Mejoras Propuestas**:
- Plantillas por tipo de cliente
- Branding personalizable
- Firma digital
- Versionamiento de reportes
- Comparador de versiones

---

## 5. Índices y Métricas del Sistema

### 5.1 Métricas de Desarrollo

```typescript
interface DevelopmentMetrics {
  // Métricas de tamaño
  linesOfCode: number
  functionPoints: number
  storyPoints: number
  
  // Métricas de esfuerzo
  totalHours: number
  hoursPerModule: Record<string, number>
  hoursPerDeveloper: Record<string, number>
  
  // Métricas de complejidad
  cyclomaticComplexity: number
  cognitiveComplexity: number
  technicalDebt: number
  
  // Métricas de tiempo
  developmentDays: number
  calendarDays: number
  velocity: number // story points por sprint
  
  // Métricas de calidad
  testCoverage: number
  bugDensity: number
  codeReviewTime: number
  
  // Métricas de costo
  totalCost: number
  costPerFeature: number
  costPerLOC: number
}
```

### 5.2 Fórmulas de Estimación

**Productividad Base**:
```
Horas por LOC = Total_Horas_Históricas / Total_LOC_Históricas
```

**Factor de Complejidad**:
```
Factor = 1 + (Complejidad - 5) * 0.1
// Complejidad escala 1-10, 5 es neutral
```

**Factor de Experiencia del Equipo**:
```
Factor = (Años_Experiencia_Promedio / 5) ^ 0.5
// Normalizado a 5 años de experiencia
```

**Estimación Final**:
```
Horas_Estimadas = LOC_Estimadas * Horas_por_LOC * 
                  Factor_Complejidad * 
                  Factor_Tecnología * 
                  Factor_Equipo
```

---

## 6. Base de Datos - Schema Supabase

### 6.1 Tablas Principales

```sql
-- Usuarios y autenticación (manejado por Supabase Auth)

-- Organizaciones
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT NOT NULL,
  country TEXT,
  currency TEXT DEFAULT 'MXN',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Perfiles de especialistas
CREATE TABLE specialist_profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID REFERENCES organizations(id),
  level TEXT NOT NULL CHECK (level IN ('junior', 'semi-senior', 'senior')),
  technology TEXT NOT NULL,
  hourly_rate_local DECIMAL(10,2),
  hourly_rate_international DECIMAL(10,2),
  skills JSONB,
  experience_years INTEGER,
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Desarrolladores internos
CREATE TABLE developers (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID REFERENCES organizations(id),
  name TEXT NOT NULL,
  level TEXT NOT NULL,
  skills JSONB,
  hourly_rate DECIMAL(10,2),
  projects_completed INTEGER DEFAULT 0,
  total_hours DECIMAL(10,2) DEFAULT 0,
  specializations TEXT[],
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Proyectos históricos
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID REFERENCES organizations(id),
  name TEXT NOT NULL,
  description TEXT,
  start_date DATE,
  end_date DATE,
  total_hours DECIMAL(10,2),
  lines_of_code INTEGER,
  complexity_level INTEGER CHECK (complexity_level BETWEEN 1 AND 10),
  technologies JSONB,
  modules JSONB,
  team_size INTEGER,
  total_cost DECIMAL(12,2),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Módulos de proyectos
CREATE TABLE project_modules (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  project_id UUID REFERENCES projects(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  hours_spent DECIMAL(10,2),
  lines_of_code INTEGER,
  complexity INTEGER CHECK (complexity BETWEEN 1 AND 10),
  developer_id UUID REFERENCES developers(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Estimaciones
CREATE TABLE estimations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID REFERENCES organizations(id),
  project_name TEXT NOT NULL,
  specifications_url TEXT, -- URL del PDF en Supabase Storage
  analysis JSONB, -- Resultado del análisis con IA
  model_used TEXT, -- Modelo de estimación utilizado
  estimated_hours_optimistic DECIMAL(10,2),
  estimated_hours_probable DECIMAL(10,2),
  estimated_hours_pessimistic DECIMAL(10,2),
  estimated_cost DECIMAL(12,2),
  modules JSONB, -- Desglose por módulo
  specialists_required JSONB,
  additional_costs JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Retroalimentación de estimaciones
CREATE TABLE estimation_feedback (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  estimation_id UUID REFERENCES estimations(id),
  actual_hours DECIMAL(10,2),
  actual_cost DECIMAL(12,2),
  deviation_percentage DECIMAL(5,2),
  deviation_reasons TEXT[],
  modules_feedback JSONB,
  lessons_learned TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Costos adicionales
CREATE TABLE additional_costs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID REFERENCES organizations(id),
  category TEXT NOT NULL,
  service_name TEXT NOT NULL,
  cost_type TEXT CHECK (cost_type IN ('monthly', 'annual', 'per_use', 'one_time')),
  cost_amount DECIMAL(10,2),
  currency TEXT DEFAULT 'USD',
  provider TEXT,
  description TEXT,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Datos de mercado (cache)
CREATE TABLE market_data (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  data_type TEXT NOT NULL, -- 'exchange_rate', 'salary_benchmark', etc.
  region TEXT,
  data JSONB,
  source TEXT,
  valid_until TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Parámetros de estimación (para el learning)
CREATE TABLE estimation_parameters (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  organization_id UUID REFERENCES organizations(id),
  parameter_type TEXT NOT NULL, -- 'technology_weight', 'complexity_factor', etc.
  parameter_key TEXT NOT NULL,
  parameter_value JSONB,
  confidence_score DECIMAL(3,2), -- 0.00 a 1.00
  sample_size INTEGER, -- Cuántos proyectos respaldan este parámetro
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(organization_id, parameter_type, parameter_key)
);
```

### 6.2 Índices para Rendimiento

```sql
-- Índices para búsquedas frecuentes
CREATE INDEX idx_projects_org ON projects(organization_id);
CREATE INDEX idx_projects_technologies ON projects USING GIN (technologies);
CREATE INDEX idx_estimations_org ON estimations(organization_id);
CREATE INDEX idx_developers_org ON developers(organization_id);
CREATE INDEX idx_market_data_type ON market_data(data_type, valid_until);
```

### 6.3 Row Level Security (RLS)

```sql
-- Habilitar RLS
ALTER TABLE organizations ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE estimations ENABLE ROW LEVEL SECURITY;
-- ... aplicar a todas las tablas

-- Políticas de ejemplo
CREATE POLICY "Users can view their org data" ON projects
  FOR SELECT USING (
    organization_id IN (
      SELECT organization_id FROM user_organizations 
      WHERE user_id = auth.uid()
    )
  );
```

---

## 7. Flujo de Usuario Principal

### 7.1 Proceso de Estimación Completo

```mermaid
graph TD
  A[Iniciar Sesión] --> B[Nueva Estimación]
  B --> C[Subir PDF con Especificaciones]
  C --> D[Chat con IA - Análisis]
  D --> E{Análisis Completo?}
  E -->|No| D
  E -->|Sí| F[Seleccionar Modelo de Estimación]
  F --> G[Configurar Parámetros]
  G --> H[Agregar Costos Adicionales]
  H --> I[Generar Estimación]
  I --> J[Revisar Desglose]
  J --> K{Ajustar?}
  K -->|Sí| G
  K -->|No| L[Generar Reporte]
  L --> M[Exportar PDF/Excel]
  M --> N[Guardar Estimación]
  N --> O[Posterior: Registrar Feedback]
```

### 7.2 Wireframes Sugeridos

**Dashboard Principal**:
- Resumen de estimaciones activas
- Métricas de precisión del sistema
- Proyectos recientes
- Accesos rápidos

**Interfaz de Chat**:
- Panel izquierdo: Historial de conversación
- Panel central: Chat con IA
- Panel derecho: Datos extraídos en tiempo real
- Área superior: Upload de documentos

**Página de Estimación**:
- Wizard paso a paso (4-5 pasos)
- Vista previa en tiempo real
- Gráficos de distribución de costos
- Tabla de desglose por módulo

---

## 8. Características de PWA

### 8.1 Configuración PWA

```json
// public/manifest.json
{
  "name": "Sistema de Estimación de Costos",
  "short_name": "CostEstimator",
  "description": "Estima costos de desarrollo con IA",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0070f3",
  "icons": [
    {
      "src": "/icons/icon-192x192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "/icons/icon-512x512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
```

### 8.2 Service Worker

- Cache de assets estáticos
- Offline fallback para vistas principales
- Background sync para estimaciones en cola
- Push notifications (opcional)

---

## 9. Integración con OpenRouter

### 9.1 Configuración

```typescript
// lib/openrouter.ts
import OpenAI from 'openai';

const openrouter = new OpenAI({
  baseURL: "https://openrouter.ai/api/v1",
  apiKey: process.env.OPENROUTER_API_KEY,
  defaultHeaders: {
    "HTTP-Referer": process.env.NEXT_PUBLIC_SITE_URL,
    "X-Title": "Cost Estimation System"
  }
});

export async function analyzeSpecifications(
  pdfText: string,
  conversationHistory: Message[]
) {
  const response = await openrouter.chat.completions.create({
    model: "anthropic/claude-3.5-sonnet", // o el modelo preferido
    messages: [
      {
        role: "system",
        content: `Eres un experto en análisis de proyectos de software. 
        Analiza las especificaciones y extrae:
        - Módulos y funcionalidades
        - Tecnologías requeridas
        - Complejidad estimada (1-10)
        - Perfiles necesarios
        - Riesgos potenciales
        
        Responde SIEMPRE en formato JSON estructurado.`
      },
      ...conversationHistory,
      {
        role: "user",
        content: `Analiza estas especificaciones:\n\n${pdfText}`
      }
    ],
    response_format: { type: "json_object" }
  });
  
  return JSON.parse(response.choices[0].message.content);
}
```

### 9.2 Prompt Engineering para Estimaciones

```typescript
const ESTIMATION_PROMPT = `
Analiza el siguiente proyecto y proporciona una estimación detallada.

INFORMACIÓN DEL PROYECTO:
${projectInfo}

HISTORIAL DE PROYECTOS SIMILARES:
${similarProjects}

PARÁMETROS DE LA EMPRESA:
- Productividad promedio: ${metrics.productivity} LOC/hora
- Factor de complejidad típico: ${metrics.complexityFactor}
- Velocidad de equipo: ${metrics.velocity} story points/sprint

INSTRUCCIONES:
1. Identifica todos los módulos del sistema
2. Para cada módulo, estima:
   - Líneas de código aproximadas
   - Complejidad (1-10)
   - Horas de desarrollo
   - Perfil de desarrollador requerido
3. Considera factores de riesgo
4. Proporciona estimaciones optimista, probable y pesimista

FORMATO DE RESPUESTA (JSON):
{
  "modules": [
    {
      "name": "string",
      "description": "string",
      "linesOfCode": number,
      "complexity": number,
      "hoursOptimistic": number,
      "hoursProbable": number,
      "hoursPessimistic": number,
      "requiredProfile": "junior|semi-senior|senior",
      "technologies": ["string"],
      "risks": ["string"]
    }
  ],
  "totalEstimate": {
    "optimistic": number,
    "probable": number,
    "pessimistic": number
  },
  "recommendations": ["string"]
}
`;
```

---

## 10. Despliegue en Vercel

### 10.1 Variables de Entorno

```env
# .env.local
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# OpenRouter
OPENROUTER_API_KEY=your_openrouter_key
NEXT_PUBLIC_SITE_URL=https://your-domain.com

# APIs Externas (Opcionales)
EXCHANGE_RATE_API_KEY=your_key
MARKET_DATA_API_KEY=your_key

# Configuración
NEXT_PUBLIC_DEFAULT_CURRENCY=MXN
NEXT_PUBLIC_DEFAULT_LANGUAGE=es
```

### 10.2 Configuración de Vercel

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "framework": "nextjs",
  "regions": ["iad1"],
  "env": {
    "NEXT_PUBLIC_SUPABASE_URL": "@supabase-url",
    "NEXT_PUBLIC_SUPABASE_ANON_KEY": "@supabase-anon-key",
    "OPENROUTER_API_KEY": "@openrouter-key"
  },
  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "s-maxage=0"
        }
      ]
    }
  ]
}
```

### 10.3 Optimizaciones de Performance

- **ISR (Incremental Static Regeneration)** para páginas de reportes
- **Route Handlers** con streaming para respuestas de IA largas
- **Image Optimization** con next/image
- **Code Splitting** automático por rutas
- **Edge Functions** para APIs de bajo latency

---

## 11. Plan de Implementación

### 11.1 Fase 1: Fundación (Semanas 1-2)

**Objetivos**:
- Setup del proyecto Next.js
- Configuración de Supabase
- Autenticación básica
- Schema de base de datos

**Entregables**:
- Proyecto inicializado con estructura de carpetas
- Base de datos configurada con tablas principales
- Sistema de login/registro funcional
- Dashboard básico

**Tareas Técnicas**:
```bash
# Inicializar proyecto
npx create-next-app@latest cost-estimator --typescript --tailwind --app
cd cost-estimator

# Instalar dependencias principales
npm install @supabase/supabase-js @supabase/auth-helpers-nextjs
npm install openai
npm install pdf-parse
npm install recharts
npm install zod
npm install react-hook-form

# Instalar dependencias de desarrollo
npm install -D @types/node @types/react
```

### 11.2 Fase 2: Módulo de Chat e IA (Semanas 3-4)

**Objetivos**:
- Interfaz de chat funcional
- Integración con OpenRouter
- Upload y parsing de PDFs
- Análisis de especificaciones con IA

**Componentes a Desarrollar**:
- `components/chat/ChatInterface.tsx`
- `components/chat/MessageList.tsx`
- `components/chat/FileUpload.tsx`
- `lib/openrouter.ts`
- `lib/pdf-parser.ts`
- `app/api/chat/route.ts`
- `app/api/upload/route.ts`

**Features**:
- Chat en tiempo real con streaming
- Historial de conversaciones
- Indicadores de typing
- Manejo de errores robusto

### 11.3 Fase 3: Gestión de Datos (Semanas 5-6)

**Objetivos**:
- CRUD de perfiles de especialistas
- CRUD de proyectos históricos
- CRUD de desarrolladores
- Dashboard de métricas

**Componentes a Desarrollar**:
- `app/specialists/page.tsx`
- `app/projects/page.tsx`
- `app/developers/page.tsx`
- `components/forms/SpecialistForm.tsx`
- `components/forms/ProjectForm.tsx`
- `components/tables/DataTable.tsx`
- `lib/validations/schemas.ts`

**Features**:
- Tablas con paginación y filtros
- Formularios con validación
- Importación masiva (CSV/Excel)
- Exportación de datos

### 11.4 Fase 4: Motor de Estimación (Semanas 7-9)

**Objetivos**:
- Implementar modelos de estimación
- Motor de cálculo de costos
- Búsqueda de proyectos similares
- Ajuste por factores

**Componentes a Desarrollar**:
- `lib/estimation-models.ts`
- `lib/cost-calculator.ts`
- `lib/similarity-engine.ts`
- `app/estimation/new/page.tsx`
- `app/api/estimate/route.ts`

**Algoritmos Clave**:
```typescript
// Ejemplo: Búsqueda de proyectos similares
function findSimilarProjects(target: ProjectAnalysis) {
  const projects = await fetchHistoricalProjects();
  
  return projects
    .map(project => ({
      project,
      similarity: calculateSimilarity(target, project)
    }))
    .filter(item => item.similarity > 0.6)
    .sort((a, b) => b.similarity - a.similarity)
    .slice(0, 5);
}

function calculateSimilarity(
  target: ProjectAnalysis,
  historical: Project
): number {
  const techScore = jaccardSimilarity(
    target.technologies,
    historical.technologies
  );
  
  const complexityScore = 1 - Math.abs(
    target.complexity - historical.complexity
  ) / 10;
  
  const sizeScore = 1 - Math.abs(
    target.estimatedLOC - historical.lines_of_code
  ) / Math.max(target.estimatedLOC, historical.lines_of_code);
  
  return (techScore * 0.4 + complexityScore * 0.3 + sizeScore * 0.3);
}
```

### 11.5 Fase 5: Retroalimentación y Aprendizaje (Semanas 10-11)

**Objetivos**:
- Sistema de feedback
- Ajuste automático de parámetros
- Métricas de precisión
- Análisis de desviaciones

**Componentes a Desarrollar**:
- `app/feedback/[id]/page.tsx`
- `lib/learning-engine.ts`
- `lib/accuracy-tracker.ts`
- `components/analytics/AccuracyDashboard.tsx`

**Lógica de Aprendizaje**:
```typescript
interface LearningUpdate {
  parameterId: string;
  oldValue: number;
  newValue: number;
  confidence: number;
  sampleSize: number;
}

async function updateFromFeedback(
  feedback: EstimationFeedback
): Promise<LearningUpdate[]> {
  const updates: LearningUpdate[] = [];
  
  // Actualizar factor de tecnología
  for (const tech of feedback.technologies) {
    const currentFactor = await getParameter('tech_factor', tech);
    const adjustmentRatio = feedback.actual / feedback.estimated;
    
    // Media móvil exponencial
    const alpha = 0.2; // factor de aprendizaje
    const newFactor = currentFactor * (1 - alpha) + 
                     adjustmentRatio * alpha;
    
    updates.push({
      parameterId: `tech_factor:${tech}`,
      oldValue: currentFactor,
      newValue: newFactor,
      confidence: calculateConfidence(sampleSize),
      sampleSize: sampleSize + 1
    });
  }
  
  return updates;
}
```

### 11.6 Fase 6: Reportes y Costos Adicionales (Semanas 12-13)

**Objetivos**:
- Generador de reportes PDF
- Exportación a Excel
- Gestión de costos adicionales
- Plantillas personalizables

**Componentes a Desarrollar**:
- `lib/report-generator.ts`
- `lib/pdf-generator.ts`
- `app/reports/[id]/page.tsx`
- `app/costs/page.tsx`
- `components/reports/ReportPreview.tsx`

**Librerías para PDFs**:
```typescript
// Opción 1: @react-pdf/renderer
import { Document, Page, Text, View, StyleSheet } from '@react-pdf/renderer';

// Opción 2: Puppeteer (en API route)
import puppeteer from 'puppeteer-core';
import chrome from 'chrome-aws-lambda';

async function generatePDF(html: string) {
  const browser = await puppeteer.launch({
    args: chrome.args,
    executablePath: await chrome.executablePath,
  });
  
  const page = await browser.newPage();
  await page.setContent(html);
  const pdf = await page.pdf({ format: 'A4' });
  
  await browser.close();
  return pdf;
}
```

### 11.7 Fase 7: Integraciones Externas (Semanas 14-15)

**Objetivos**:
- Integrar APIs de mercado
- Sistema de cache inteligente
- Actualización automática de tarifas
- Tipo de cambio en tiempo real

**Componentes a Desarrollar**:
- `lib/market-integrations/exchange-rate.ts`
- `lib/market-integrations/salary-data.ts`
- `lib/cache-manager.ts`
- `app/api/market/route.ts`

**Ejemplo de Integración**:
```typescript
// lib/market-integrations/exchange-rate.ts
export async function getExchangeRate(
  from: string,
  to: string
): Promise<number> {
  // Verificar cache primero
  const cached = await getCachedRate(from, to);
  if (cached && !isCacheExpired(cached)) {
    return cached.rate;
  }
  
  // Fetch de API externa
  const response = await fetch(
    `https://api.exchangerate-api.com/v4/latest/${from}`
  );
  const data = await response.json();
  
  const rate = data.rates[to];
  
  // Guardar en cache (válido por 24 horas)
  await cacheRate(from, to, rate, 24 * 60 * 60);
  
  return rate;
}
```

### 11.8 Fase 8: PWA y Optimizaciones (Semanas 16-17)

**Objetivos**:
- Configurar PWA completo
- Service Worker avanzado
- Optimizar rendimiento
- Testing completo

**Tareas**:
- Implementar manifest.json
- Crear service worker
- Configurar caching strategies
- Optimizar bundle size
- Lighthouse audit > 90 en todas las métricas
- Testing E2E con Playwright/Cypress

**Service Worker**:
```typescript
// public/sw.js
const CACHE_NAME = 'cost-estimator-v1';
const urlsToCache = [
  '/',
  '/dashboard',
  '/offline',
  '/styles/main.css',
  '/scripts/main.js'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(urlsToCache))
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then(response => {
        if (response) {
          return response;
        }
        return fetch(event.request);
      })
  );
});
```

---

## 12. Seguridad

### 12.1 Medidas de Seguridad Implementadas

**Autenticación y Autorización**:
- Supabase Auth con JWT tokens
- Row Level Security (RLS) en todas las tablas
- Rate limiting en API routes
- Validación de permisos por organización

**Protección de Datos**:
- Encriptación en tránsito (HTTPS)
- Encriptación en reposo (Supabase)
- Sanitización de inputs
- Validación con Zod schemas

**APIs y Secrets**:
- Variables de entorno para keys
- Nunca exponer API keys en frontend
- Rotación periódica de secrets
- Middleware de autenticación en API routes

**Ejemplo de Middleware de Seguridad**:
```typescript
// middleware.ts
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs';
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export async function middleware(req: NextRequest) {
  const res = NextResponse.next();
  const supabase = createMiddlewareClient({ req, res });
  
  // Verificar sesión
  const {
    data: { session },
  } = await supabase.auth.getSession();
  
  // Proteger rutas privadas
  if (!session && req.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', req.url));
  }
  
  // Rate limiting (ejemplo simple)
  const ip = req.ip ?? 'anonymous';
  const rateLimit = await checkRateLimit(ip);
  
  if (!rateLimit.allowed) {
    return new NextResponse('Too Many Requests', { status: 429 });
  }
  
  return res;
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/:path*']
};
```

### 12.2 Validación de Datos

```typescript
// lib/validations/schemas.ts
import { z } from 'zod';

export const ProjectSchema = z.object({
  name: z.string().min(3).max(200),
  description: z.string().optional(),
  start_date: z.coerce.date(),
  end_date: z.coerce.date().optional(),
  total_hours: z.number().positive(),
  lines_of_code: z.number().int().positive(),
  complexity_level: z.number().int().min(1).max(10),
  technologies: z.array(z.string()).min(1),
  team_size: z.number().int().positive(),
  total_cost: z.number().positive()
});

export const EstimationSchema = z.object({
  project_name: z.string().min(3).max(200),
  specifications_url: z.string().url().optional(),
  model_used: z.enum([
    'analogous',
    'parametric',
    'three_point',
    'ai_based'
  ]),
  modules: z.array(z.object({
    name: z.string(),
    hours: z.number().positive(),
    cost: z.number().positive(),
    complexity: z.number().int().min(1).max(10)
  }))
});
```

---

## 13. Testing

### 13.1 Estrategia de Testing

**Unit Tests** (Jest + React Testing Library):
- Funciones de cálculo
- Componentes individuales
- Utilidades y helpers

**Integration Tests**:
- API routes
- Flujos de datos
- Integración con Supabase

**E2E Tests** (Playwright):
- Flujo completo de estimación
- Autenticación
- Generación de reportes

**Ejemplo de Test**:
```typescript
// __tests__/lib/cost-calculator.test.ts
import { calculateProjectCost } from '@/lib/cost-calculator';

describe('Cost Calculator', () => {
  it('should calculate basic project cost', () => {
    const modules = [
      { hours: 100, hourlyRate: 50 },
      { hours: 50, hourlyRate: 75 }
    ];
    
    const result = calculateProjectCost(modules);
    
    expect(result.total).toBe(8750); // 100*50 + 50*75
  });
  
  it('should apply complexity factor', () => {
    const modules = [{ hours: 100, hourlyRate: 50 }];
    const complexityFactor = 1.5;
    
    const result = calculateProjectCost(modules, { complexityFactor });
    
    expect(result.total).toBe(7500); // 100*50*1.5
  });
});
```

### 13.2 Coverage Goals

- **Unit Tests**: > 80% coverage
- **Integration Tests**: Todos los API routes
- **E2E Tests**: Flujos críticos de negocio

---

## 14. Monitoreo y Analytics

### 14.1 Herramientas de Monitoreo

**Vercel Analytics**:
- Core Web Vitals
- Page views
- Performance metrics

**Sentry** (Opcional):
- Error tracking
- Performance monitoring
- Release tracking

**Custom Analytics**:
```typescript
// lib/analytics.ts
export const trackEvent = async (
  eventName: string,
  properties?: Record<string, any>
) => {
  // Enviar a tu sistema de analytics
  await fetch('/api/analytics', {
    method: 'POST',
    body: JSON.stringify({
      event: eventName,
      properties,
      timestamp: new Date().toISOString()
    })
  });
};

// Uso
trackEvent('estimation_created', {
  model_used: 'parametric',
  total_cost: 50000,
  modules_count: 5
});
```

### 14.2 KPIs del Sistema

**Métricas de Negocio**:
- Número de estimaciones generadas
- Precisión promedio de estimaciones
- Tiempo promedio de generación
- Tasa de conversión (estimación → proyecto)

**Métricas Técnicas**:
- Tiempo de respuesta de API
- Tasa de errores
- Disponibilidad del sistema
- Uso de OpenRouter (tokens/costos)

---

## 15. Roadmap de Mejoras Futuras

### 15.1 Corto Plazo (3-6 meses)

- **Multi-idioma**: Soporte para inglés y español
- **Templates de proyectos**: Plantillas predefinidas por industria
- **Comparador de estimaciones**: Comparar múltiples escenarios
- **Notificaciones**: Alertas de proyectos y actualizaciones
- **Mobile app nativa**: React Native o Flutter

### 15.2 Mediano Plazo (6-12 meses)

- **Colaboración en tiempo real**: Múltiples usuarios editando
- **Integración con Jira/Trello**: Sincronización de tareas
- **API pública**: Para integraciones de terceros
- **Marketplace de plantillas**: Compartir templates entre usuarios
- **BI Dashboard avanzado**: Análisis predictivo con gráficos avanzados

### 15.3 Largo Plazo (12+ meses)

- **Machine Learning propio**: Entrenar modelos específicos
- **Blockchain para auditoría**: Trazabilidad inmutable
- **Inteligencia de mercado**: Análisis de tendencias de la industria
- **Asistente de propuestas**: Generación automática de propuestas comerciales
- **Integración con ERPs**: SAP, Oracle, etc.

---

## 16. Documentación Adicional Requerida

### 16.1 Documentos Técnicos

- **README.md**: Setup y guía de desarrollo
- **API_DOCS.md**: Documentación de endpoints
- **DATABASE.md**: Schema y relaciones
- **DEPLOYMENT.md**: Guía de despliegue
- **CONTRIBUTING.md**: Guía para contribuidores

### 16.2 Documentos de Usuario

- **Manual de usuario**: Guía paso a paso
- **FAQ**: Preguntas frecuentes
- **Video tutorials**: Screencast de funcionalidades
- **Best practices**: Guía de mejores prácticas para estimaciones

---

## 17. Consideraciones Finales

### 17.1 Costos Estimados de Operación Mensual

| Servicio | Costo (USD) | Notas |
|----------|-------------|-------|
| Vercel Pro | $20 | Para uso comercial |
| Supabase Pro | $25 | 8GB storage, 100GB bandwidth |
| OpenRouter | $50-200 | Variable según uso |
| Dominios | $15/año | Dominio personalizado |
| **Total** | **~$95-245/mes** | Escalable según uso |

### 17.2 Tiempo Estimado de Desarrollo

- **Desarrollo completo**: 17 semanas (4.25 meses)
- **MVP funcional**: 9 semanas (2.25 meses)
- **Team sugerido**: 
  - 1 Full-stack developer (Next.js + Supabase)
  - 1 UI/UX designer (primeras 4 semanas)
  - 1 QA tester (últimas 4 semanas)

### 17.3 Riesgos Identificados

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| Costos de OpenRouter exceden presupuesto | Media | Alto | Implementar cache agresivo, limitar requests |
| Precisión baja de estimaciones | Alta | Alto | Iteración constante, feedback loop fuerte |
| Complejidad de integración con APIs externas | Media | Medio | Diseñar para fallar gracefully, usar fallbacks |
| Performance con grandes volúmenes de datos | Baja | Medio | Paginación, índices DB, caching |

---

## 18. Conclusión

Este sistema representa una **solución integral y moderna** para la estimación de costos de desarrollo de software, combinando:

✅ **IA Generativa** (OpenRouter) para análisis inteligente  
✅ **Base de datos robusta** (Supabase) con RLS  
✅ **Framework moderno** (Next.js 14+) con PWA  
✅ **Múltiples modelos** de estimación de costos  
✅ **Aprendizaje continuo** mediante feedback  
✅ **Reportes profesionales** personalizables  
✅ **Integraciones** con fuentes de mercado  

El sistema está diseñado para **crecer y evolucionar** con el tiempo, mejorando su precisión conforme se registran más proyectos y se recibe más retroalimentación.

**Próximos pasos recomendados**:
1. Validar requerimientos con stakeholders
2. Crear prototipos de UI/UX en Figma
3. Setup inicial del proyecto (Fase 1)
4. Desarrollo iterativo siguiendo el plan de implementación
5. Testing continuo y ajustes basados en feedback

---

**Documento creado para**: Taller de Desarrollo de Software  
**Versión**: 1.0  
**Fecha**: Noviembre 2025  
**Stack**: Next.js + Supabase + OpenRouter + Vercel