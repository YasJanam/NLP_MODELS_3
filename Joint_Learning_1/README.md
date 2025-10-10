## Joint-Learning

تسک کمکی ای که ما استفاده کردیم MLM (Masked-Language-Modeling) هستش. به این شکل که یک تکست که یه بخشیش ماسک شده به مدل داده میشه. این مدل دو خروجی داره (مدل دو تا head داره ). یک خروجی برای تشخیص ماسک شده ها هست و خروجی دیگه برای طبقه بندی متن هستش .طبیعتا چون مدل دو تا head داره، دو تا loss هم داره. این دو تا loss با یک ضریبی با هم جمع میشن و تبدیل به یک loss میشن. 
#### CLASSES :

##### MLMClassificationDataset
این کلاس دیتاست مورد نیاز برای آموزش همزمان روی هر دو تسک MLM و Seq-Classification را آماده میکند. text ها و label های دیتاست اصلی را به کلاس میدهیم. خروجی، نمونه ای از جنس Dataset است که تکست هایش ماسک شده و توکنایز شده هستند و لیبل های لازم برای هر دو تسک را دارد.
##### InitWeight
کلاسی برای مقداردهی اولیه وزن های مدل
##### conv_Attention
پیاده سازی یک attention با کانولوشن یک بعدی
##### gru_Attention_2
پیاده سازی attention با خروجی(output) واحد gru
##### lin_Attention
پیاده سازی linear attention 
##### lin_relu_ffn
پیاده سازی یک بلاک feedforward با لایه خطی و relu
##### lin_gelu_ffn
پیاده سازی یک بلاک feedforward با لایه خطی و gelu
##### MultiHeadAttention
کلاسی برای پیاده کردن MultiHeadAttention با هر attention ای
##### CustomTransformer
ساخت ترنسفورمر با هر attention و ffn ای
##### SharedBlock
این کلاس یک شبکه با لیستی از ترنسفورمر ها پیاده میکند. این بلاک، همان مدل بدون head ها و embedding ها است ! با این بلاک و دو head ، مدلی برای آموزش همزمان روی دو تسک آماده میشود. 
##### MTLModel
این مدل همان بلاک SharedBlock همراه با  head ها و لایه Embedding است. در حقیقت مدل کامل، این است.
##### LitModule
کلاسی برای مدیریت فرآیند آموزش. بدست آوردن loss هر تسک و محاسبه loss کلی با ترکیب آنها در این کلاس انجام میشود. 
