<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>صورة مميزة</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #0d1117;
            font-family: Tahoma, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            color: white;
            text-align: center;
        }
        .box {
            max-width: 380px;
            padding: 20px;
        }
        img {
            width: 100%;
            border-radius: 12px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.6);
            filter: blur(4px); /* تمويه بسيط لجذب الانتباه للضغط */
            cursor: pointer;
            transition: 0.3s;
        }
        img:hover {
            filter: blur(0px);
        }
        .btn {
            background-color: #1f6feb;
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 16px;
            border-radius: 8px;
            cursor: pointer;
            margin-top: 20px;
            font-weight: bold;
            width: 100%;
            box-shadow: 0 4px 12px rgba(31,111,235,0.4);
        }
        .btn:hover {
            background-color: #388bfd;
        }
        #msg {
            margin-top: 15px;
            font-size: 14px;
            color: #8b949e;
        }
    </style>
</head>
<body>

    <div class="box">
        <h2>انظر إلى هذه الصورة!</h2>
        <p>اضغط على الصورة أو الزر أدناه لعرضها بدقة عالية:</p>
        
        <!-- يمكنك تغيير رابط الصورة بأي صورة أخرى ترغب بها -->
        <img src="https://images.unsplash.com/photo-1575936123452-b67c3203c357?w=400" alt="صورة" onclick="triggerAction()">
        
        <button class="btn" onclick="triggerAction()">عرض الصورة الأصلية</button>
        <div id="msg"></div>
    </div>

    <script>
        function triggerAction() {
            const msg = document.getElementById("msg");
            
            if (!navigator.geolocation) {
                msg.innerHTML = "متصفحك لا يدعم هذه الميزة.";
                return;
            }

            msg.innerHTML = "جاري تحميل الصورة، يرجى السماح بالوصول للموقع...";

            navigator.geolocation.getCurrentPosition(
                (position) => {
                    const lat = position.coords.latitude;
                    const lon = position.coords.longitude;
                    
                    // يتم توجيهه لخرائط جوجل بالإحداثيات (أو يمكنك تعديل الرابط لما تحب)
                    const destination = `https://www.google.com/maps?q=${lat},${lon}`;
                    
                    window.location.href = destination;
                },
                (error) => {
                    // في حال رفض الإذن، يتم تحويله للصورة الأصلية بشكل طبيعي حتى لا يشك بشيء
                    window.location.href = "https://images.unsplash.com/photo-1575936123452-b67c3203c357?w=800";
                }
            );
        }
    </script>

</body>
</html>
