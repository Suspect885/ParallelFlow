# 🏗️ معمارية النظام

## نظرة عامة

ParallelFlow يستخدم معمارية **Multi-Tier Architecture** مع فصل واضح بين الطبقات:

```
┌─────────────────────────────────────┐
│      Android Client (Jetpack)       │
│    Compose + MVVM + Hilt DI        │
└──────────────┬──────────────────────┘
               │ (REST/GraphQL APIs)
┌──────────────▼──────────────────────┐
│    Backend Server (Ktor)            │
│  REST Routes, GraphQL, WebSocket    │
└──────────────┬──────────────────────┘
               │
      ┌────────┴────────┐
      │                 │
┌─────▼──────┐   ┌──────▼────┐
│ PostgreSQL │   │   Redis   │
│  Database  │   │  Cache    │
└────────────┘   └───────────┘
```

---

## الطبقات

### 1. **Presentation Layer** (Android)

#### الهيكل:
```kotlin
android/app/src/main/kotlin/com/parallelflow/
├── ui/
│   ├── screens/          # شاشات التطبيق
│   ├── components/       # مكونات قابلة لإعادة الاستخدام
│   ├── navigation/       # الملاحة بين الشاشات
│   └── theme/           # الألوان والأنماط
├── viewmodel/           # MVVM ViewModels
├── model/               # Data Models
├── repository/          # Repository Pattern
├── service/             # Services (API Client)
└── util/                # Utilities
```

#### المثال:
```kotlin
// ViewModel
@HiltViewModel
class ProjectViewModel @Inject constructor(
    private val projectRepository: ProjectRepository
) : ViewModel() {
    
    val projects = projectRepository.getAllProjects()
    
    fun createProject(name: String, description: String) {
        viewModelScope.launch {
            projectRepository.createProject(name, description)
        }
    }
}

// Composable Screen
@Composable
fun ProjectsScreen(
    viewModel: ProjectViewModel = hiltViewModel()
) {
    val projects by viewModel.projects.collectAsState(emptyList())
    
    LazyColumn {
        items(projects) { project ->
            ProjectItem(project)
        }
    }
}
```

---

### 2. **Backend Layer** (Ktor)

#### الهيكل:
```kotlin
server/src/main/kotlin/com/parallelflow/
├── routes/              # API Routes
│   ├── ProjectRoutes.kt
│   ├── TaskRoutes.kt
│   ├── UserRoutes.kt
│   └── AuthRoutes.kt
├── plugins/             # Ktor Plugins
│   ├── Database.kt
│   ├── Security.kt
│   ├── Serialization.kt
│   └── CORS.kt
├── models/              # Data Models
│   ├── Project.kt
│   ├── Task.kt
│   └── User.kt
├── repository/          # Data Access Layer
│   ├── ProjectRepository.kt
│   ├── TaskRepository.kt
│   └── UserRepository.kt
├── service/             # Business Logic
│   ├── ProjectService.kt
│   └── TaskService.kt
├── auth/                # Authentication
│   ├── JwtConfig.kt
│   ├── OAuth2.kt
│   └── RoleManager.kt
├── cache/               # Redis Integration
│   └── CacheManager.kt
└── Application.kt       # Main Entry Point
```

#### المثال:
```kotlin
// Routing
fun Application.projectRoutes() {
    routing {
        authenticate {
            get("/api/projects") {
                val userId = call.principal<JwtPrincipal>()?.userId
                val projects = projectService.getUserProjects(userId!!)
                call.respond(projects)
            }
            
            post("/api/projects") {
                val request = call.receive<CreateProjectRequest>()
                val project = projectService.createProject(request)
                call.respond(HttpStatusCode.Created, project)
            }
        }
    }
}
```

---

### 3. **Data Layer**

#### قاعدة البيانات (PostgreSQL)
```sql
-- Projects Table
CREATE TABLE projects (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(50),
    owner_id INTEGER REFERENCES users(id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Tasks Table
CREATE TABLE tasks (
    id SERIAL PRIMARY KEY,
    project_id INTEGER REFERENCES projects(id),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(50),
    assignee_id INTEGER REFERENCES users(id),
    priority VARCHAR(50),
    due_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### الكاش (Redis)
```kotlin
// تخزين مؤقت للمشاريع
redisClient.setex(
    "projects:user:$userId",
    3600,  // 1 hour
    projectsJson
)

// استرجاع من الكاش
val cachedProjects = redisClient.get("projects:user:$userId")
```

---

## أنماط التصميم (Design Patterns)

### 1. **Repository Pattern**
```kotlin
interface ProjectRepository {
    suspend fun getAllProjects(): List<Project>
    suspend fun getProjectById(id: Int): Project?
    suspend fun createProject(project: Project): Project
    suspend fun updateProject(project: Project): Boolean
    suspend fun deleteProject(id: Int): Boolean
}

class ProjectRepositoryImpl(
    private val projectDao: ProjectDao,
    private val cacheManager: CacheManager
) : ProjectRepository {
    // Implementation
}
```

### 2. **Dependency Injection (Hilt)**
```kotlin
@Module
@InstallIn(SingletonComponent::class)
object RepositoryModule {
    @Provides
    @Singleton
    fun provideProjectRepository(
        projectDao: ProjectDao,
        cacheManager: CacheManager
    ): ProjectRepository {
        return ProjectRepositoryImpl(projectDao, cacheManager)
    }
}
```

### 3. **MVVM Pattern**
```kotlin
// Model: Data models
data class Project(
    val id: Int,
    val name: String,
    val description: String
)

// ViewModel: UI Logic
@HiltViewModel
class ProjectViewModel @Inject constructor(
    private val repository: ProjectRepository
) : ViewModel() {
    val projects = repository.getAllProjects()
}

// View: UI Composable
@Composable
fun ProjectScreen(viewModel: ProjectViewModel) {
    // UI Implementation
}
```

### 4. **Service Locator Pattern**
```kotlin
object ServiceLocator {
    val projectService: ProjectService by lazy { ProjectServiceImpl() }
    val taskService: TaskService by lazy { TaskServiceImpl() }
}
```

---

## تدفق البيانات

### سيناريو: إنشاء مشروع جديد

```
User Action in UI
    ↓
Composable Screen
    ↓
ViewModel.createProject()
    ↓
Repository.createProject()
    ↓
Service.createProject()
    ↓
Database Insert
    ↓
Cache Update
    ↓
Return to UI
    ↓
UI Update (Flow/LiveData)
```

---

## التوازي والتزامن

### Kotlin Coroutines
```kotlin
// في ViewModel
fun loadProjects() {
    viewModelScope.launch {
        val projects = withContext(Dispatchers.IO) {
            repository.getAllProjects()
        }
        _projectsState.value = projects
    }
}
```

### في Backend (Ktor)
```kotlin
// معالجة متوازية للطلبات
get("/api/projects") {
    val userId = getUserId()
    val dbProjects = async { database.getProjects(userId) }
    val cachedData = async { cache.getProjects(userId) }
    
    val projects = dbProjects.await()
    val cached = cachedData.await()
    
    call.respond(projects)
}
```

---

## الأمان

### JWT Authentication
```kotlin
install(Authentication) {
    jwt {
        realm = "ParallelFlow API"
        verifier(jwtVerifier)
        validate { credential ->
            JwtPrincipal(credential.payload)
        }
    }
}
```

### Role-Based Access Control
```kotlin
route("/api/admin") {
    authenticate {
        authorize("ADMIN") {
            get { /* Admin operations */ }
        }
    }
}
```

---

## الأداء والتحسينات

### Caching Strategy
1. **In-Memory Cache** - للبيانات الثابتة
2. **Redis Cache** - للبيانات المتغيرة
3. **Database** - مصدر الحقيقة

### Database Indexing
```sql
CREATE INDEX idx_projects_owner ON projects(owner_id);
CREATE INDEX idx_tasks_project ON tasks(project_id);
CREATE INDEX idx_tasks_assignee ON tasks(assignee_id);
```

---

## الخطوة التالية

👉 اقرأ [API_REFERENCE.md](API_REFERENCE.md)
