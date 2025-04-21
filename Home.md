 Design-Pattern !<br>
Creational  Pattern <br>
به الگوهای طراحی که برای حل مشکلات مربوط به ایجاد اشیا در نرم افزار ارائه شده اند، الگوهای طراحی سازنده یا Creational می‌گویند. متداول‌ترین دیزاین پترن‌های سازنده عبارتند از :

الگوهای Creational در طراحی نرم‌افزار، روش‌هایی برای ساخت آبجکت‌ها هستند که فرآیند ایجاد آن‌ها را انعطاف‌پذیر، قابل توسعه و کمتر وابسته به کلاس‌های خاص می‌کنند. این الگوها زمانی اهمیت پیدا می‌کنند که سیستم شما نیاز به ساخت اشیاء پیچیده یا تغییر نوع اشیاء در زمان اجرا دارد در واقع الگوهای Creational مثل جعبه ابزاری هستند که به شما کمک می‌کنند آبجکت‌ها را در نرم‌افزار به بهترین شکل ممکن بسازید. هر الگو برای حل یک مشکل خاص در فرآیند ساخت آبجکت طراحی شده است.<br>
[Singleton](https://7learn.com/blog/singleton-design-patterns)<br>
[ Factory Method](https://7learn.com/blog/factory-design-patterns)<br>
[Prototype](https://7learn.com/blog/prototype-design-pattern)<br>
[Abstract Factory](https://7learn.com/blog/abstract-factory-design-patterns)<br>
[Builder](https://7learn.com/blog/builder-design-pattern)<br>
Object Pool<br>
دیزاین پترن‌ها کمک می‌کنند تا طراحی نرم‌افزارها بهبود یابد، کد قابل فهم‌تر شود، کیفیت و قابلیت نگهداری نرم‌افزار افزایش یابد و ارتباط در تیم توسعه بهبود یابد.

 ## ۱.Factory Method (متد کارخانه) 

مشکل:  
می‌خواهید یک رستوران مدیریت کنید. منوی شما شامل پیتزا و برگر است. اما هر شعبه ممکن است پیتزا و برگر خاص خودش را سرو کند (مثلاً پیتزا ایتالیایی در شعبه رم و پیتزا آمریکایی در شعبه نیویورک).  

راه‌حل:  
- یک متد مجازی به نام `CreatePizza()` و `CreateBurger()` در کلاس اصلی رستوران تعریف کنید.  
- هر شعبه (مثلاً `ItalianRestaurant` یا `AmericanRestaurant`) این متدها را بازنویسی می‌کند تا نوع خاص پیتزا/برگر را برگرداند.  


```csharp
abstract class Restaurant {
    public Pizza OrderPizza() {
        Pizza pizza = CreatePizza();
        pizza.Prepare();
        pizza.Bake();
        return pizza;
    }
    protected abstract Pizza CreatePizza();
}

class ItalianRestaurant : Restaurant {
    protected override Pizza CreatePizza() => new ItalianPizza();
}

class AmericanRestaurant : Restaurant {
    protected override Pizza CreatePizza() => new AmericanPizza();
}

```

---
 ##  ۲. Abstract Factory (کارخانه انتزاعی)  <br>
مشکل:  
می‌خواهید یک مجموعه کامل از مبلمان (صندلی، میز، مبل) را در سبک‌های مختلف (مدرن، کلاسیک) تولید کنید.  

راه‌حل:  
- یک کارخانه انتزاعی (`IFurnitureFactory`) بسازید که متدهایی برای ساخت هر جزء مبلمان دارد.  
- برای هر سبک، یک کارخانه جداگانه (مثلاً `ModernFactory` یا `ClassicFactory`) پیاده‌سازی کنید.  

```csharp
interface IFurnitureFactory {
    Chair CreateChair();
    Table CreateTable();
}

class ModernFactory : IFurnitureFactory {
    public Chair CreateChair() => new ModernChair();
    public Table CreateTable() => new ModernTable();
}

class Client {
    private IFurnitureFactory _factory;
    public Client(IFurnitureFactory factory) => _factory = factory;
    public void BuildSet() {
        Chair chair = _factory.CreateChair();
        Table table = _factory.CreateTable();
    }
}
```
---
## ۳. Builder (سازنده)  <br>

مشکل:  
می‌خواهید یک خانه با جزئیات پیچیده (اتاق‌ها، پنجره‌ها، سقف) بسازید. اما ممکن است خانه‌ها در مراحل ساخت یا مصالح متفاوت باشند.  

راه‌حل:  
- یک سازنده (`IHouseBuilder`) تعریف کنید که مراحل ساخت خانه را مشخص می‌کند.  
- هر سازنده (مثلاً `WoodenHouseBuilder` یا `ConcreteHouseBuilder`) این مراحل را به روش خودش پیاده‌سازی می‌کند.  

مثال کد (C):  
```csharp
interface IHouseBuilder {
    void BuildWalls();
    void BuildRoof();
    House GetHouse();
}

class WoodenHouseBuilder : IHouseBuilder {
    private House _house = new House();
    public void BuildWalls() => _house.Walls = "Wooden Walls";
    public void BuildRoof() => _house.Roof = "Wooden Roof";
    public House GetHouse() => _house;
}

class Director {
    public House Construct(IHouseBuilder builder) {
        builder.BuildWalls();
        builder.BuildRoof();
        return builder.GetHouse();
    }
}
```
---
# ۴. Prototype (نمونه اولیه)  <br>
مشکل:  
می‌خواهید از یک طرح لباس خاص، چندین نسخه کپی بگیرید تا تغییرات کوچکی در هر نسخه ایجاد کنید.  

راه‌حل:  
- هر لباس متد `Clone()` دارد که یک کپی از خودش برمی‌گرداند.  
- می‌توانید از طرح اصلی (پروتوتایپ) کپی بگیرید و جزئیات را تغییر دهید.  

مثال کد (C):  
```csharp
abstract class Dress {
    public string Color { get; set; }
    public abstract Dress Clone();
}

class TShirt : Dress {
    public override Dress Clone() => new TShirt { Color = this.Color };
}

// استفاده:
Dress original = new TShirt { Color = "Red" };
Dress copy = original.Clone();
copy.Color = "Blue"; // تغییر رنگ بدون تاثیر روی طرح اصلی
```

---
## ۵. Singleton (تک‌نمونه)  <br>
مشکل:  
می‌خواهید مطمئن شوید یک تنها یک مدیر در سیستم وجود دارد و همه به همان یک نمونه دسترسی دارند.  

راه‌حل:  
- کلاس مدیر را طوری طراحی کنید که نتوان از آن بیش از یک نمونه ساخت.  
- یک متد استاتیک برای دسترسی به همان نمونه ایجاد کنید.  

مثال کد (C):  
```csharp
class Manager {
    private static Manager _instance;
    private Manager() { } // سازنده خصوصی
    
    public static Manager Instance {
        get {
            if (_instance == null)
                _instance = new Manager();
            return _instance;
        }
    }
}

// استفاده:
Manager mgr = Manager.Instance;
```

---
مقایسه الگوها در یک نگاه  
| الگو                | کاربرد اصلی                      | مثال واقعی                  |  
|----------------------|----------------------------------|----------------------------|  
| Factory Method   | ساخت آبجکت با اجازه به زیرکلاس‌ها | رستوران با منوی متفاوت     |  
| Abstract Factory | ساخت خانواده‌ای از آبجکت‌ها     | تولید مبلمان در سبک‌های مختلف |  
| Builder          | ساخت آبجکت‌های پیچیده مرحله‌ای  | ساختن خانه با مصالح مختلف  |  
| Prototype        | کپی کردن نمونه‌های موجود        | تکثیر طرح لباس با تغییرات  |  
| Singleton        | ایجاد تنها یک نمونه از کلاس     | مدیر سیستم یکپارچه         |  

---
 ##نکات طلایی برای انتخاب الگو  <br>
- اگر می‌خواهید نوع آبجکت را در زمان اجرا تغییر دهید → Factory Method یا Abstract Factory.  
- اگر می‌خواهید فرآیند ساخت را از اجزای آن جدا کنید → Builder.  
- اگر کارایی در ساخت آبجکت‌های مشابه مهم است → Prototype.  
- اگر می‌خواهید تنها یک نمونه از کلاس وجود داشته باشد → Singleton.  
