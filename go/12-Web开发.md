# 第十二章：Web开发

## 12.1 HTTP服务

### 创建HTTP服务器

**基本HTTP服务器：**

```go
import "net/http"

func basicServer() {
    // 简单路由
    http.HandleFunc("/", homeHandler)
    http.HandleFunc("/api/users", usersHandler)

    // 启动服务器
    http.ListenAndServe(":8080", nil)
}

func homeHandler(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello, World!"))
}

func usersHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.Write([]byte(`{"users": ["张三", "李四"]}`))
}
```

**使用http.FileServer：**

```go
import "net/http"

func fileServerExample() {
    // 静态文件服务
    http.Handle("/static/", http.StripPrefix("/static/", http.FileServer(http.Dir("static"))))

    // 单页应用
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        http.ServeFile(w, r, "index.html")
    })

    http.ListenAndServe(":8080", nil)
}
```

### 路由处理

**自定义路由：**

```go
type Router struct {
    routes map[string]map[string]http.HandlerFunc
}

func NewRouter() *Router {
    return &Router{
        routes: make(map[string]map[string]http.HandlerFunc),
    }
}

func (r *Router) Add(method, path string, handler http.HandlerFunc) {
    if r.routes[path] == nil {
        r.routes[path] = make(map[string]http.HandlerFunc)
    }
    r.routes[path][method] = handler
}

func (r *Router) ServeHTTP(w http.ResponseWriter, req *http.Request) {
    if handlers, ok := r.routes[req.URL.Path]; ok {
        if handler, ok := handlers[req.Method]; ok {
            handler(w, req)
            return
        }
        http.Error(w, "方法不允许", http.StatusMethodNotAllowed)
        return
    }
    http.NotFound(w, req)
}

// 使用
func customRouterExample() {
    router := NewRouter()
    router.Add("GET", "/api/users", getUsers)
    router.Add("POST", "/api/users", createUser)

    http.ListenAndServe(":8080", router)
}
```

### 中间件模式

**日志中间件：**

```go
type LoggingMiddleware struct {
    next http.Handler
}

func (l *LoggingMiddleware) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    start := time.Now()
    l.next.ServeHTTP(w, r)
    log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
}

// 使用中间件
func middlewareExample() {
    handler := http.HandlerFunc(homeHandler)
    loggedHandler := &LoggingMiddleware{next: handler}

    http.Handle("/", loggedHandler)
    http.ListenAndServe(":8080", nil)
}
```

**多个中间件：**

```go
// 认证中间件
type AuthMiddleware struct {
    next http.Handler
}

func (a *AuthMiddleware) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    token := r.Header.Get("Authorization")
    if token == "" {
        http.Error(w, "未授权", http.StatusUnauthorized)
        return
    }
    a.next.ServeHTTP(w, r)
}

// CORS中间件
type CORSMiddleware struct {
    next http.Handler
}

func (c *CORSMiddleware) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Access-Control-Allow-Origin", "*")
    w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE")
    c.next.ServeHTTP(w, r)
}

// 组合中间件
func withMiddlewares(h http.Handler, m ...func(http.Handler) http.Handler) http.Handler {
    for i := len(m) - 1; i >= 0; i-- {
        h = m[i](h)
    }
    return h
}

func chainExample() {
    handler := http.HandlerFunc(homeHandler)

    // 应用多个中间件
    wrapped := withMiddlewares(
        handler,
        LoggingMiddleware,
        AuthMiddleware,
        CORSMiddleware,
    )

    http.Handle("/", wrapped)
}
```

**中间件链：**

```go
type Middleware func(http.Handler) http.Handler

func Chain(handler http.Handler, m ...Middleware) http.Handler {
    for i := len(m) - 1; i >= 0; i-- {
        handler = m[i](handler)
    }
    return handler
}

func Logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Printf("请求: %s %s", r.Method, r.URL.Path)
        next.ServeHTTP(w, r)
    })
}

func Recovery(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if r := recover(); r != nil {
                log.Printf("恢复panic: %v", r)
                http.Error(w, "内部服务器错误", http.StatusInternalServerError)
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

### 模板渲染（html/template）

**基本模板：**

```go
import (
    "html/template"
    "net/http"
)

var tmpl = template.Must(template.New("index").Parse(`
<html>
<head><title>{{.Title}}</title></head>
<body>
    <h1>{{.Title}}</h1>
    <ul>
    {{range .Items}}
        <li>{{.}}</li>
    {{end}}
    </ul>
</body>
</html>
`))

func templateHandler(w http.ResponseWriter, r *http.Request) {
    data := map[string]any{
        "Title": "我的页面",
        "Items": []string{"苹果", "香蕉", "橙子"},
    }

    err := tmpl.Execute(w, data)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
    }
}
```

**模板继承：**

```go
// 基础模板 base.html
const baseTmpl = `
{{define "base"}}
<!DOCTYPE html>
<html>
<head>
    <title>{{block "title" .}}默认标题{{end}}</title>
</head>
<body>
    {{block "content" .}}{{end}}
</body>
</html>
{{end}}
`

// 页面模板
const pageTmpl = `
{{template "base" .}}
{{define "title"}}{{.Title}}{{end}}
{{define "content"}}
    <h1>{{.Heading}}</h1>
    <p>{{.Content}}</p>
{{end}}
`

func templateInheritance() {
    tmpl := template.Must(template.New("base").Parse(baseTmpl))
    tmpl = template.Must(tmpl.Parse(pageTmpl))

    data := map[string]any{
        "Title":   "主页",
        "Heading": "欢迎",
        "Content": "这是一个示例页面",
    }

    tmpl.Execute(os.Stdout, data)
}
```

## 12.2 常用框架

### Gin框架

**基本使用：**

```go
import "github.com/gin-gonic/gin"

func ginExample() {
    // 创建路由器
    r := gin.Default()

    // GET路由
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "message": "pong",
        })
    })

    // 路径参数
    r.GET("/user/:id", func(c *gin.Context) {
        id := c.Param("id")
        c.JSON(200, gin.H{
            "user_id": id,
        })
    })

    // 查询参数
    r.GET("/search", func(c *gin.Context) {
        q := c.Query("q")
        page := c.DefaultQuery("page", "1")
        c.JSON(200, gin.H{
            "query": q,
            "page":  page,
        })
    })

    // POST请求
    r.POST("/user", func(c *gin.Context) {
        var json map[string]any
        if c.ShouldBindJSON(&json) == nil {
            c.JSON(200, gin.H{
                "message": "success",
                "data":    json,
            })
        } else {
            c.JSON(400, gin.H{"error": "无效的JSON"})
        }
    })

    r.Run(":8080")
}
```

**Gin中间件：**

```go
func ginMiddlewareExample() {
    r := gin.Default()

    // 全局中间件
    r.Use(gin.Logger())
    r.Use(gin.Recovery())

    // 自定义中间件
    r.Use(func(c *gin.Context) {
        c.Header("X-Custom-Header", "value")
    })

    // 路由组中间件
    api := r.Group("/api")
    api.Use(func(c *gin.Context) {
        // 认证逻辑
    })

    api.GET("/data", func(c *gin.Context) {
        c.JSON(200, gin.H{"data": "protected"})
    })

    r.Run()
}
```

### Echo框架

**基本使用：**

```go
import "github.com/labstack/echo/v4"

func echoExample() {
    e := echo.New()

    // 注册路由
    e.GET("/hello", func(c echo.Context) error {
        return c.JSON(200, map[string]string{
            "message": "Hello, World!",
        })
    })

    e.GET("/users/:id", func(c echo.Context) error {
        id := c.Param("id")
        return c.JSON(200, map[string]string{
            "id": id,
        })
    })

    // 绑定JSON
    type User struct {
        Name  string `json:"name"`
        Email string `json:"email"`
    }

    e.POST("/users", func(c echo.Context) error {
        u := new(User)
        if err := c.Bind(u); err != nil {
            return err
        }
        return c.JSON(200, u)
    })

    e.Start(":8080")
}
```

### Fiber框架

**基本使用：**

```go
import "github.com/gofiber/fiber/v2"

func fiberExample() {
    app := fiber.New()

    app.Get("/", func(c *fiber.Ctx) error {
        return c.SendString("Hello, World!")
    })

    app.Get("/api/:id", func(c *fiber.Ctx) error {
        return c.JSON(fiber.Map{
            "id": c.Params("id"),
        })
    })

    app.Post("/api/data", func(c *fiber.Ctx) error {
        var data map[string]string
        if err := c.BodyParser(&data); err != nil {
            return err
        }
        return c.JSON(data)
    })

    app.Listen(":8080")
}
```

**框架对比：**

| 特性 | 原生http | Gin | Echo | Fiber |
|------|---------|-----|------|-------|
| 性能 | 中等 | 高 | 高 | 最高 |
| 特性 | 基础 | 丰富 | 非常丰富 | 丰富 |
| 学习曲线 | 易 | 中等 | 中等 | 易 |
| 生态 | 无 | 大 | 大 | 中等 |
| 内存占用 | 低 | 中等 | 中等 | 最低 |

**选择框架的建议：**
- 原生http：简单项目、定制化需求
- Gin：成熟稳定、文档完善、生态丰富
- Echo：特性丰富、性能好
- Fiber：极致性能、高并发场景

**Web开发最佳实践：**

```go
// 1. 结构化项目
// main.go
package main

func main() {
    app := NewApp()
    if err := app.Run(":8080"); err != nil {
        log.Fatal(err)
    }
}

// 2. 配置管理
type Config struct {
    Port         string
    DatabaseURL  string
    JWTSecret    string
}

// 3. 错误处理
type APIError struct {
    Code    int    `json:"code"`
    Message string `json:"message"`
}

func (e APIError) Error() string {
    return e.Message
}

// 4. 日志记录
func loggerExample() {
    r := gin.Default()

    r.Use(gin.LoggerWithFormatter(func(param gin.LogFormatterParams) string {
        return fmt.Sprintf("[%s] %s %s %s %d %s\n",
            param.TimeStamp,
            param.Method,
            param.Path,
            param.Request.Proto,
            param.StatusCode,
            param.Latency,
        )
    }))
}

// 5. 数据库集成
func databaseIntegration() {
    r := gin.Default()

    db := initDB()

    r.GET("/users", func(c *gin.Context) {
        users, err := getUsers(db)
        if err != nil {
            c.JSON(500, gin.H{"error": err.Error()})
            return
        }
        c.JSON(200, users)
    })
}
```
