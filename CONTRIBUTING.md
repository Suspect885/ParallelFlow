# 🤝 دليل المساهمة

شكراً لاهتمامك بالمساهمة في ParallelFlow! نرحب بجميع أشكال المساهمات.

---

## 📋 قبل البدء

1. **اقرأ مدونة السلوك** - [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
2. **تحقق من المشاكل المفتوحة** - قد تكون مهمتك مطلوبة بالفعل
3. **افهم الهيكل** - اقرأ [ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## 🚀 خطوات المساهمة

### 1. Fork المستودع
```bash
git clone https://github.com/YOUR_USERNAME/ParallelFlow.git
cd ParallelFlow
```

### 2. أنشئ فرع للميزة
```bash
git checkout -b feature/your-feature-name
# أو للإصلاح
git checkout -b fix/issue-number
```

### 3. اتبع معايير الكود
```kotlin
// استخدم Kotlin style guide
// - تسمية PascalCase للـ classes
// - تسمية camelCase للـ functions و variables
// - استخدم val بدلاً من var عند الإمكان

class ProjectViewModel @Inject constructor(
    private val repository: ProjectRepository
) : ViewModel() {
    
    private val _projectsState = MutableStateFlow<List<Project>>(emptyList())
    val projectsState = _projectsState.asStateFlow()
    
    fun loadProjects() {
        // Implementation
    }
}
```

### 4. أضفِ الاختبارات
```kotlin
class ProjectViewModelTest {
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()
    
    private lateinit var viewModel: ProjectViewModel
    private val mockRepository = mockk<ProjectRepository>()
    
    @Before
    fun setup() {
        viewModel = ProjectViewModel(mockRepository)
    }
    
    @Test
    fun `loadProjects should update state`() = runTest {
        // Arrange
        val expectedProjects = listOf(Project(1, "Test"))
        coEvery { mockRepository.getAllProjects() } returns expectedProjects
        
        // Act
        viewModel.loadProjects()
        
        // Assert
        assertEquals(expectedProjects, viewModel.projectsState.value)
    }
}
```

### 5. Commit التغييرات
```bash
# استخدم رسائل commit واضحة
git commit -m "feat: add project creation feature"
# أو
git commit -m "fix: resolve crash in task deletion"
# أو
git commit -m "docs: update installation guide"

# نوع الرسالة:
# feat: ميزة جديدة
# fix: إصلاح خطأ
# docs: تحديثات التوثيق
# style: تنسيق الكود
# refactor: إعادة هيكلة
# perf: تحسينات الأداء
# test: اختبارات جديدة
```

### 6. Push للـ Branch
```bash
git push origin feature/your-feature-name
```

### 7. فتح Pull Request
1. اذهب إلى المستودع الأصلي
2. اضغط **New Pull Request**
3. اختر فرعك
4. ملأ وصف واضح للـ PR

---

## 📝 قالب وصف Pull Request

```markdown
## الوصف
وصف مختصر لما تفعله هذه PR

## النوع
- [ ] ميزة جديدة
- [ ] إصلاح خطأ
- [ ] تحسين الأداء
- [ ] تحديث التوثيق

## الاختبارات
قم بإدراج الخطوات المستخدمة للاختبار:
1. ...
2. ...
3. ...

## الصور / الفيديو (اختياري)
أضفِ لقطات شاشة أو فيديو إذا لزم الأمر

## المراجع
أغلق المشاكل ذات الصلة: Closes #123
```

---

## 🐛 الإبلاغ عن الأخطاء

### قالب الإبلاغ
```markdown
## الوصف
وصف واضح للخطأ

## خطوات الإعادة
1. ...
2. ...
3. ...

## السلوك المتوقع
...

## السلوك الفعلي
...

## البيئة
- نظام التشغيل: 
- إصدار Android / JDK:
- إصدار التطبيق:

## السجلات / Stack Trace
```log
// إلصق السجلات هنا
```
```

---

## ✨ طلب ميزة جديدة

```markdown
## الوصف
وصف الميزة المطلوبة

## الحل المقترح
كيف تقترح تنفيذ هذه الميزة

## البدائل
أي بدائل فكرت فيها

## السياق الإضافي
معلومات إضافية مفيدة
```

---

## 📚 معايير الكود

### Kotlin Style Guide
- ✅ استخدم 4 مسافات للمحاذاة
- ✅ أسطر بحد أقصى 120 حرف
- ✅ استخدم `val` بدلاً من `var`
- ✅ اكتب Kdoc للـ public functions
- ✅ استخدم const للـ constants

### Documentation
- ✅ كل function عام يجب أن يحتوي على Kdoc
- ✅ شرح المعاملات والقيمة المرجعة
- ✅ أضفِ أمثلة عند الحاجة

```kotlin
/**
 * إنشاء مشروع جديد
 *
 * @param name اسم المشروع
 * @param description وصف المشروع
 * @return المشروع الذي تم إنشاؤه
 * @throws IllegalArgumentException إذا كان الاسم فارغاً
 */
suspend fun createProject(name: String, description: String): Project
```

### Testing
- ✅ كل ميزة جديدة تحتاج اختبارات
- ✅ كل إصلاح يحتاج اختبار يعيد إنتاج الخطأ
- ✅ تغطية الأكواد يجب أن تكون ≥ 80%

---

## 🔄 عملية المراجعة

1. **المراجعة التلقائية** - اختبارات CI/CD
2. **مراجعة الكود** - من قبل maintainers
3. **الموافقة** - عند استيفاء جميع الشروط
4. **المدمج** - سيتم دمج PR

---

## 💡 نصائح للمساهمة الناجحة

✅ **افعل:**
- ابدأ برسالة في الـ issue قبل بدء العمل
- اختبر كودك محلياً
- اكتب رسائل commit واضحة
- حافظ على PR صغير (أقل من 400 سطر)
- استجب للتعليقات بشكل بنّاء

❌ **لا تفعل:**
- تغيير style المشروع
- إضافة التبعيات دون موافقة
- فتح PR متعلقة بقضايا غير موجودة
- إهمال الاختبارات

---

## 🎓 الموارد المفيدة

- [Kotlin Style Guide](https://kotlinlang.org/docs/coding-conventions.html)
- [Android Architecture Patterns](https://developer.android.com/guide/architecture)
- [Ktor Documentation](https://ktor.io/docs/)
- [Git Best Practices](https://git-scm.com/book/)

---

## ❓ لديك سؤال؟

- 📧 افتح **Discussion** على GitHub
- 💬 شارك على **Issues**
- 👥 انضم إلى مجتمعنا

---

**شكراً على مساهمتك! 🙏**
