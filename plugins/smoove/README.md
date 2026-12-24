# smoove for Claude

More business growth, less marketing effort. Tell Claude what you want to achieve, and smoove, your digital growth partner, helps you get there, even without marketing expertise. See what works, understand your customers, and grow your business with emails, SMS, landing pages, automations and business journeys, all in one conversation.

Automations are created and activated as part of a business journey. Claude can also work with your lists, custom fields and business profile. You choose the account and the permissions when you connect, and you stay in control of what is sent and published.

## Connect your account

In Claude, open **Plugins → smoove → Connectors** and choose **Connect**. In Claude Code, open the list of MCP servers and select **smoove**.

Sign in as a smoove administrator in your browser. Choose one account and review the requested permissions. Keep passwords and verification codes out of chat.

Account operations require a paid smoove plan. A free account can check the connection and identity only. Your organization may also need to enable the connector.

## Try these requests

Use an address from your account in place of the example. For the second request, choose an account with at least one sent email.

1. **Contact history** — “Show me the communication history for dana@example.com over the last 30 days.”
2. **Email results** — “Find my most recently sent email by send time. Show its subject, send time, sends, opens, clicks and bounces.”
3. **SMS draft** — “Save an SMS draft inviting customers to our weekend sale. Don’t schedule or send it.”

The first two requests read account data. The third saves a draft in smoove. Email statistics can take up to 72 minutes to refresh.

## Read a contact’s history

The read-only `communication-line-presenter` skill looks up one contact and lists each recorded event in its own row, newest first, in Hebrew or English. It uses `search_contacts` and `get_contact_communications`. If several contacts match, choose the right record. The default period is 90 days.

If the table is partial, request an **earlier date range**. For example, if you asked for March and the oldest row is March 18, ask for March 1–18 of the same year. Including March 18 helps recover events earlier that day. A single busy day can still exceed the limit.

## Before approving a change

- **Permissions.** Write access is specific to the type of asset you change. Direct email and SMS sends, including scheduled sends, require the respective channel’s send permission.
- **Email and SMS.** Saving a draft does not send it. Check the content, recipients and time before sending. An unscheduled send is immediate. A sent message cannot be recalled.
- **Existing content.** Generating an email or landing page with an existing item ID replaces its content. Ask for a new item to preserve the original.
- **Landing pages.** Creating a page publishes it immediately. Updating one republishes it.
- **Business journeys.** Activating a journey and activating its automation are separate actions. Activating an automation publishes it. It can send messages when its conditions are met. Review the trigger, audience and messages first.
- **Custom fields.** Deleting a field permanently removes its values from every contact.

## Data and support

The plugin connects Claude to smoove and guides how it presents contact history. It runs no code on your computer and has no storage of its own. Claude sends authorized requests to smoove and receives results, which can include contact details, message content and CRM notes. Check for personal information before sharing a conversation.

The smoove MCP server records technical logs and keeps no separate copy of your account data. When you use AI to generate or edit an email or landing page, smoove’s AI service receives your prompt and content retrieved from website addresses you provide.

To disconnect, open **Connectors** in Claude, select smoove and choose **Disconnect**. Reconnect to switch accounts. If an action needs another permission, review the request and approve it only if you want to grant that access. Contact your administrator if the permission is unavailable.

[Contact support](https://www.smoove.io/contact-us/) · [Help center](https://skb.smoove.io/) · [Connector documentation](https://mcp.smoove.io/docs/mcp.html) · [Privacy](https://www.smoove.io/privacy-policy/) · [Terms](https://www.smoove.io/terms-of-use/) · [License](LICENSE)

## smoove בעברית

יותר צמיחה עסקית, פחות מאמץ שיווקי. מספרים ל־Claude מה רוצים להשיג, ו־smoove, השותפה הדיגיטלית לצמיחה עסקית, עוזרת להגיע לשם, גם בלי ידע בשיווק. אפשר לראות מה עובד, להכיר טוב יותר את הלקוחות ולהצמיח את העסק עם מיילים, הודעות SMS, דפי נחיתה, אוטומציות ומסעות עסקיים, הכל בשיחה אחת.

האוטומציות נוצרות ומופעלות כחלק ממסע עסקי. אפשר לעבוד גם עם רשימות, שדות מותאמים אישית והפרופיל העסקי. את החשבון ואת ההרשאות בוחרים בחיבור, והשליטה במה שנשלח ומתפרסם נשארת אצלכם.

### חיבור החשבון

ב־Claude פותחים את **Plugins**, בוחרים ב־**smoove** ובלשונית **Connectors** לוחצים על **Connect**. ב־Claude Code פותחים את רשימת שרתי ה־MCP ובוחרים ב־**smoove**. לאחר מכן נכנסים בדפדפן כמנהלי חשבון ב־smoove, בוחרים חשבון אחד ובודקים את ההרשאות המבוקשות. אין להקליד סיסמאות או קודי אימות בצ׳אט.

הפעולות בחשבון זמינות בתוכנית בתשלום. בתוכנית החינמית אפשר לבדוק את החיבור ואת זהות המשתמש בלבד. בארגונים ייתכן שיידרש אישור מנהל.

### בקשות לדוגמה

1. **ציר תקשורת**

   ״הצג לי את ציר התקשורת של דנה לוי ב־30 הימים האחרונים.״ החליפו את השם בשם של איש קשר בחשבון שלכם.

2. **תוצאות דיוור**

   ״מצא את המייל האחרון שנשלח לפי מועד השליחה. הצג את שורת הנושא, מועד השליחה ומספר השליחות, הפתיחות, ההקלקות וההחזרות.״

3. **טיוטת SMS**

   ״שמור בחשבון טיוטת SMS שמזמינה לקוחות למבצע סוף השבוע. אל תתזמן ואל תשלח אותה.״

שתי הבקשות הראשונות מיועדות לקריאה בלבד. השלישית שומרת טיוטה בחשבון. עדכון נתוני הדיוור עשוי להימשך עד 72 דקות.

### איך קוראים את ציר התקשורת

אם יש כמה התאמות, בוחרים את איש הקשר הרצוי. כל אירוע מופיע בשורה נפרדת, מהחדש לישן. ברירת המחדל היא 90 יום. הצגת הציר אינה משנה דבר בחשבון.

אם מוצג רק חלק מהאירועים, בקשו **טווח תאריכים מוקדם יותר**. למשל, אם ביקשתם את חודש מרץ והשורה המוקדמת ביותר היא מ־18 במרץ, בקשו את 1 עד 18 במרץ באותה שנה, כולל היום האחרון. כך תוכלו לראות גם אירועים מוקדמים יותר באותו יום. ביום עמוס במיוחד ייתכן שגם התוצאה היומית תהיה חלקית.

### לפני אישור פעולה

- **הרשאות.** עריכה דורשת הרשאת כתיבה לסוג הנכס המתאים. שליחה ישירה של מייל או SMS ותזמון שליחה דורשים הרשאת שליחה לערוץ הרלוונטי.
- **מייל ו־SMS.** שמירת טיוטה אינה שולחת אותה. בדקו את התוכן, הנמענים והמועד. ללא תזמון ההודעה נשלחת מיד. אי אפשר לבטל הודעה שכבר נשלחה.
- **תוכן קיים.** יצירת מייל או דף נחיתה עם מזהה של פריט קיים מחליפה את תוכנו. כדי לשמור על המקור, בקשו ליצור פריט חדש.
- **דפי נחיתה.** יצירת דף מפרסמת אותו מיד. עדכון דף מפרסם אותו מחדש.
- **מסעות עסקיים.** הפעלת המסע והפעלת האוטומציה הן פעולות נפרדות. הפעלת האוטומציה מפרסמת אותה ויכולה להוביל לשליחת הודעות כשהתנאים מתקיימים. בדקו מראש מה מפעיל אותה, למי היא פונה ומה יישלח.
- **שדות מותאמים אישית.** מחיקת שדה מוחקת לצמיתות את הערכים שלו מכל אנשי הקשר.

### נתונים ותמיכה

התוסף מחבר את Claude לחשבון ומספק הנחיות להצגת ציר התקשורת. הוא אינו מריץ קוד מקומי ואין לו אחסון משלו. תוצאות שמוחזרות לשיחה עשויות לכלול פרטי קשר, תוכן הודעות והערות CRM. בדקו אותן לפני שיתוף השיחה.

שרת החיבור של smoove שומר יומנים טכניים ואינו שומר עותק נפרד של נתוני החשבון. ביצירה או בעריכה של מייל או דף נחיתה באמצעות AI, שירות ה־AI של smoove מקבל את ההנחיות שלכם ואת התוכן שנקרא מאתר שסיפקתם.

לניתוק, פתחו את הגדרות החיבורים ב־Claude, בחרו ב־smoove ולחצו על **Disconnect**. למעבר לחשבון אחר התחברו מחדש. אם חסרה הרשאה, בדקו מה הפעולה דורשת ואשרו אותה רק אם ברצונכם להעניק גישה זו. אם ההרשאה אינה זמינה, פנו למנהל החשבון.

[יצירת קשר](https://www.smoove.io/he/%d7%a6%d7%a8%d7%95-%d7%a7%d7%a9%d7%a8/) · [מרכז הידע](https://skb.smoove.io/) · [מדיניות פרטיות](https://www.smoove.io/he/%d7%94%d7%a6%d7%94%d7%a8%d7%aa-%d7%a4%d7%a8%d7%98%d7%99%d7%95%d7%aa/) · [תנאי שימוש](https://www.smoove.io/he/%d7%aa%d7%a0%d7%90%d7%99-%d7%a9%d7%99%d7%9e%d7%95%d7%a9/)
