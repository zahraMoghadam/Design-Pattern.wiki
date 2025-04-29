 Design-Pattern !<br>
Creational  Pattern <br>
به الگوهای طراحی که برای حل مشکلات مربوط به ایجاد اشیا در نرم افزار ارائه شده اند، الگوهای طراحی سازنده یا Creational می‌گویند. متداول‌ترین دیزاین پترن‌های سازنده عبارتند از :

الگوهای Creational در طراحی نرم‌افزار، روش‌هایی برای ساخت آبجکت‌ها هستند که فرآیند ایجاد آن‌ها را انعطاف‌پذیر، قابل توسعه و کمتر وابسته به کلاس‌های خاص می‌کنند. این الگوها زمانی اهمیت پیدا می‌کنند که سیستم شما نیاز به ساخت اشیاء پیچیده یا تغییر نوع اشیاء در زمان اجرا دارد در واقع الگوهای Creational مثل جعبه ابزاری هستند که به شما کمک می‌کنند آبجکت‌ها را در نرم‌افزار به بهترین شکل ممکن بسازید. هر الگو برای حل یک مشکل خاص در فرآیند ساخت آبجکت طراحی شده است.<br>
[ Factory Method](https://7learn.com/blog/factory-design-patterns)<br>
[Singleton](https://7learn.com/blog/singleton-design-patterns)<br>
[Prototype](https://7learn.com/blog/prototype-design-pattern)<br>
[Abstract Factory](https://7learn.com/blog/abstract-factory-design-patterns)<br>
[Builder](https://7learn.com/blog/builder-design-pattern)<br>
Object Pool<br>
دیزاین پترن‌ها کمک می‌کنند تا طراحی نرم‌افزارها بهبود یابد، کد قابل فهم‌تر شود، کیفیت و قابلیت نگهداری نرم‌افزار افزایش یابد و ارتباط در تیم توسعه بهبود یابد.

 ## ۱.Factory Method (متد کارخانه) 
<p>«یک رابط کاربری برای ساخت اشیا تعریف می‌کند و در عین حال اجازه می‌دهد تا زیر کلاس‌ها در مورد این‌که چه شی را نمونه‌سازی کنند تصمیم بگیرند. در واقع این الگو اجازه می‌دهد تا نمونه‌سازی را به زیرکلاس‌ها محول شود.»

این الگو پیچیدگی ایجاد اشیا را برای کاربر پنهان می‌کند. با استفاده از این الگو می‌توانیم بدون این‌که کلاس دقیق یک شی را مشخص کنیم آن را ایجاد و از آن استفاده کنیم. کاربر معمولا شی واقعی را ایجاد نمی‌کند، بلکه با یک واسط یا کلاس انتزاعی در ارتباط است و کل مسئولیت ایجاد کلاس واقعی را به Factory Method می‌سپارد.</p>
## سناریو:

فرض کنید یک سیستم رزرو گردشگری داریم که می‌تواند انواع مختلف رزرو (هتل، پرواز، تور) را مدیریت کند. هر نوع رزرو مراحل خاص خود را برای تایید، پرداخت و غیره دارد

۱. ساختار الگوی Factory Method

    IBooking (Product Interface): اینترفیس عمومی برای تمام رزروها.

    HotelBooking، FlightBooking (Concrete Products): پیاده‌سازی رزرو هتل و پرواز.

    BookingFactory (Creator): کلاس پایه که متد کارخانه (CreateBooking) را تعریف می‌کند.

    HotelBookingFactory، FlightBookingFactory (Concrete Creators): زیرکلاس‌هایی که نوع رزرو را مشخص می‌کنند.
## مرحله ۱: تعریف اینترفیس و کلاس‌های رزرو <br>
```csharp
// Product Interface
public interface IBooking
{
    void Confirm();
    void ProcessPayment();
}

// Concrete Products
public class HotelBooking : IBooking
{
    public void Confirm()
        => Console.WriteLine("رزرو هتل تایید شد.");

    public void ProcessPayment()
        => Console.WriteLine("پرداخت هزینه هتل انجام شد.");
}

public class FlightBooking : IBooking
{
    public void Confirm()
        => Console.WriteLine("رزرو پرواز تایید شد.");

    public void ProcessPayment()
        => Console.WriteLine("پرداخت بلیط پرواز انجام شد.");
}
```
---
 ## مرحله ۲: ایجاد Factory و زیرکلاس‌ها  <br>
```csharp
// Creator Abstract Class
public abstract class BookingFactory
{
    // Factory Method
    public abstract IBooking CreateBooking();

    public void CompleteBooking()
    {
        var booking = CreateBooking();
        booking.Confirm();
        booking.ProcessPayment();
    }
}

// Concrete Creators
public class HotelBookingFactory : BookingFactory
{
    public override IBooking CreateBooking()
        => new HotelBooking();
}

public class FlightBookingFactory : BookingFactory
{
    public override IBooking CreateBooking()
        => new FlightBooking();
}
```
---
## ۳. مرحله ۳: استفاده در کلاینت  <br>
```csharp
class Program
{
    static void Main()
    {
        // ساخت رزرو هتل
        BookingFactory hotelFactory = new HotelBookingFactory();
        hotelFactory.CompleteBooking();
        /* خروجی:
           رزرو هتل تایید شد.
           پرداخت هزینه هتل انجام شد.
        */

        // ساخت رزرو پرواز
        BookingFactory flightFactory = new FlightBookingFactory();
        flightFactory.CompleteBooking();
        /* خروجی:
           رزرو پرواز تایید شد.
           پرداخت بلیط پرواز انجام شد.
        */
    }
}
```
---
۳. توضیحات اجزای سیستم
الف) IBooking

    وظیفه: تعریف عملیات مشترک تمام رزروها (تایید و پرداخت).

    مزیت: کلاینت نیازی به دانستن جزئیات هر رزرو ندارد.

ب) BookingFactory

    وظیفه:

        تعریف متد CreateBooking() به عنوان Factory Method.

        پیاده‌سازی منطق کلی رزرو (CompleteBooking).

    مزیت: تغییر نوع رزرو بدون تاثیر بر فرآیند کلی.

ج) HotelBookingFactory و FlightBookingFactory

    وظیفه: تعیین نوع رزرو با بازنویسی CreateBooking().

    مزیت: افزودن رزروهای جدید (مثلاً TourBooking) با ایجاد زیرکلاس جدید.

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
