<h2 dir="rtl">راهنمای CIBA Flow</h2>

<p dir="rtl">به منظور احراز هویت و احراز دسترسی کاربر، می‌بایست روال زیر به ترتیب انجام شود:</p>

</br>

**<p dir="rtl" id="cibaAuthRequest">1. درخواست ارسال Push Notifications اطلاع رسانی به منظور انجام احراز هویت یا تایید تراکنش:</p>**


```csharp
var cibaAuthRequest = CibaRequest.GetBuilder()
	.SetBaseUrl("IAM_BASE_ADDRESS")				(1)
	.SetClientId("YOUR_CLIENT_ID")				(2)
	.SetClientSecret("YOUR_CLIENT_SECRET")			(3)
	.AddAcrValue("3")					(4)
	.AddAcrValue("2")					(5)
	.SetClientNotificationToken("YOUR_HOOK_TOKEN")		(6)
	.SetLoginHint("login:USERNAME")				(7)
	.SetBindingMessage("Do you grant access to Authin?")	(8)
	.SetMode(CibaRequest.Mode.Authentication)               (9)
	.Build();

var cibaAuthResult =  await cibaAuthRequest.Execute();

if (cibaAuthResult is CibaSuccessfulResponse)			(10)
{
	//push notification has sent successfully
}
else if(cibaAuthResult is CibaFailedResponse)			(11)
{
	//there is an error in sending push notification
}
```
<ol dir="rtl">
	<li>آدرس سامانه احراز هویت مثال:  <code>https://demo.authin.ir</code></li>
	<li><code>client_id</code> سامانه شما در سامانه احراز هویت (این پارامتر را از ما دریافت می‌کنید)</li>
	<li><code>client_secret</code> سامانه شما در سامانه احراز هویت (این پارامتر را از ما دریافت می‌کنید)</li>
	<li>به ترتیب مشخص می‌کند که در کلاینت کدام روش تاییدیه گرفتن از کاربر اجرا شود. عدد <code>3</code> به معنی تاییدیه گرفتن از طریق اثر انگشت است. </li>
	<li>.همانند مورد قبل این مورد اولویت بعدی را مشخص می‌کند عدد <code>2</code> به معنی تاییدیه گرفتن از طریق لمس <strong>دکمه تایید</strong> است.</li>
	<li><code>access token</code> سامانه مقصد به منظور صدا زدن اندپوینت <code>ping</code>. زمانی که کابر اعلان تراکنش را روی تلفن همراه خود تایید می‌کند، سامانه احراز هویت به اندپوینت معرفی‌شده از سامانه شما یک درخواست اطلاع رسانی از نوع <code>POST</code> ارسال می‌کند که حاوی شناسه تراکنش (<code>auth_request_id</code>) مورد نظر است.
</li>
	<li><code>username</code> کاربری که قصد ورود به سیستم را دارد. دقت شود که پارامتر مذکور باید در قالب ذکر شده ارسال شود. به طور مثال <code>login:admin</code>.</li>
	<li>متن تراکنش که  بر روی تلفن‌همراه کاربر نمایش داده شود.</li>
	<li>مشخص کننده نوع تراکنش که می‌تواند دارای دو مقدار باشد:
		<ul>
			<li><code>Authentication:</code> در سناریوی احراز هویت  از این مقدار استفاده می‌شود.</li>
			<li><code>Transaction:</code> در سناریوی تایید تراکنش از این مقدار استفاده می‌شود.</li>		
		</ul>
	</li>
	<li>پس از اجرای درخواست اگر عملیات با موفقیت صورت گرفته باشد پاسخ از نوع <code>CibaSuccessfulResponse</code> دریافت خواهد شد که حاوی شناسه تراکنش (<code>auth_request_id</code>) خواهد بود.</li>
	<li>اگر عملیات با شکست مواجه شود پاسخ از نوع <code>CibaFailedResponse</code> دریافت خواهد شد که حاوی متن خطای به وجود آمده خواهد بود.
</li>
</ol>
</br></br>

**<p dir="rtl" id="pingEndpoint">2. پیاده سازی اندپوینت <code>Ping</code> :</p>**

<p dir="rtl">پس از تایید اعلان احراز هویت یا تایید تراکنش توسط کاربر، یک درخواست از نوع <code>POST</code> به اندپوینت معرفی شده در تنظیمات سامانه شما  (<code>BackChannel Client Notification Endpoint</code>) که حاوی شناسه تراکنش (<code>auth_request_id</code>) خواهد بود ارسال می‌شود. می‌بایست با توجه به نیاز خود به روش زیر اقدام به تعریف اندپوینت مورد نظر کنید:</p>

```csharp
public class CibaPing
{
	[JsonProperty("auth_request_id")]
	public string AuthRequestId { get; set; }
}


[HttpPost]
public void CibaCallback(CibaPing cibaPing)
{
	if (cibaAuthResponse.AuthRequestId == cibaPing.AuthRequestId){
		//get token (described in next section)
		//then do your stuff here (login user or approve the transaction)
	}
}
```

</br></br>

**<p dir="rtl" id="CibaTokenRequest">3. ارسال درخواست دریافت توکن:</p>**
<p dir="rtl">پس از صدا زده شدن اندپوینت <code>Ping</code> در صورت مطابقت <code>auth_request_id</code>های دریافتی در <a href="#cibaAuthRequest">مرحله 1</a> و <a href="#pingEndpoint">مرحله 2</a> به طریق زیر اقدام به دریافت توکن نمایید:</p>

```csharp
var cibaTokenRequest = CibaTokenRequest.GetBuilder()
	.SetBaseUrl("IAM_BASE_ADDRESS")				(1)
	.SetClientId("YOUR_CLIENT_ID")				(2)
	.SetClientSecret("YOUR_CLIENT_SECRET")			(3)
	.SetAuthRequestId("AUTH_REQUEST_ID")			(4)
	.Build();

var cibaTokenResult = await cibaTokenRequest.Execute();		(5)
```
<ol dir="rtl">
	<li>آدرس سامانه احراز هویت مثال:  <code>https://demo.authin.ir</code></li>
	<li><code>client_id</code> سامانه شما در سامانه احراز هویت (این پارامتر را از ما دریافت می‌کنید)</li>
	<li><code>client_secret</code> سامانه شما در سامانه احراز هویت (این پارامتر را از ما دریافت می‌کنید)</li>
	<li><code>auth_request_id</code> دریافتی در مرحله 1 یا 2</li>
	<li>جواب دریافتی شامل <code>access_token</code>، <code>id_token</code> و <code>refresh_token</code> خواهد بود.</li>
</ol>
</br></br>

**<p dir="rtl">4. بعد از دریافت توکن لازم است تا اقدام به صحت سنجی توکن‌های دریافتی کنید. این کار دارای ۲ مرحله است:</p>**
<p dir="rtl"> 1. مرحله اول: دریافت کلید عمومی</p>

```csharp
var jwksRequest = JwksRequest.GetBuilder()
		.SetBaseUrl("IAM_BASE_ADDRESS")
		.Build();

var jwksResult = await jwksRequest.Execute();
```

<p dir="rtl"> 2. مرحله دوم: صحت سنجی و تجزیه توکن</p>

```csharp
var decodedJwt = TokenValidator.Validate(
		cibaTokenResult.AccessToken,    (1)
		jwksResult,                     (2)
		"ISSUER",                       (3)
		"AUDIENCE"                      (4)
);
```
<ol dir="rtl">
	<li><code>access_token</code> دریافتی در مرحله ۲</li>
	<li>کلید عمومی دریافتی در مرحله ۱ از مراحل صحت سنجی</li>
	<li>صادر کننده توکن مثال <code>https://www.authin.ir</code></li>
	<li>شناسه سامانه‌ای که توکن برای آن صادر شده (<code>client_id</code>)</li>
</ol>
	
<ul dir="rtl">
	<li>در صورت صحت توکن جواب دریافتی شامل فقره‌های اطلاعاتی موجود در هر توکن می‌باشد. به طور مثال شناسه کاربری با نام <code>sub</code> در <code>decodedJwt</code> قرار خواهد داشت.</li>
	<li>نیاز است تا هر دو توکن <code>access_token</code> و <code>id_token</code> به صورت جداگانه صحت‌سنجی شوند.</li>
</ul>

<blockquote dir="rtl"> توجه: به هیچ عنوان بدون صحت‌سنجی، توکن‌های دریافتی را استفاده نکنید. توکن‌ها به معنی اعتبارنامه دسترسی به سامانه شما هستند. </blockquote>
</br>
<blockquote dir="rtl">توجه: دریافت توکن معتبر به منزله تایید تراکنش می‌باشد لذا در صورتی که توکن دریافت نشود یا صحت‌سنجی توکن با موفقیت صورت نگیرد تراکنش مذبور میبایست <strong>تایید نشده</strong> در نظر گرفته شود.</blockquote>


</br>