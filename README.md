 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Miss You, Meisen</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 99%, #fad0c4 100%);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: "Arial", sans-serif;
            overflow: hidden;
        }
        .container {
            text-align: center;
            z-index: 10;
        }
        .love-text {
            font-size: 3.5rem;
            color: #fff;
            text-shadow: 0 2px 10px rgba(0,0,0,0.2);
            margin: 20px 0;
            animation: float 3s ease-in-out infinite;
        }
        .emoji {
            font-size: 4rem;
            margin: 15px 0;
            animation: bounce 2s ease-in-out infinite;
        }
        /* 漂浮特效 */
        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-15px); }
        }
        @keyframes bounce {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        /* 满屏飘动爱心样式 */
        .heart {
            position: absolute;
            width: 20px;
            height: 20px;
            background: #ff4757;
            transform: rotate(45deg);
            opacity: 0.7;
            animation: floatHeart 8s ease-in-out infinite;
        }
        .heart:before, .heart:after {
            content: "";
            position: absolute;
            width: 20px;
            height: 20px;
            background: #ff4757;
            border-radius: 50%;
        }
        .heart:before { top: -10px; left: 0; }
        .heart:after { top: 0; left: -10px; }
        /* 飘动动画：上下左右随机移动 */
        @keyframes floatHeart {
            0% { 
                transform: rotate(45deg) translate(0, 0); 
                opacity: 0.5;
            }
            25% { transform: rotate(45deg) translate(30px, -30px); opacity: 0.8; }
            50% { transform: rotate(45deg) translate(0, -60px); opacity: 1; }
            75% { transform: rotate(45deg) translate(-30px, -30px); opacity: 0.8; }
            100% { 
                transform: rotate(45deg) translate(0, 0); 
                opacity: 0.5;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="emoji">💖</div>
        <div class="love-text">I miss u Meisen</div>
    </div>

    <script>
        // 自定义配置
        const HEART_COLOR = "#ff4757"; // 爱心颜色（可换#ff69b4粉色、#ff0000红色）
        const HEART_COUNT = 150; // 满屏爱心数量

        // 批量生成满屏飘动爱心
        function createHearts() {
            const body = document.body;
            
            for (let i = 0; i < HEART_COUNT; i++) {
                const heart = document.createElement("div");
                heart.className = "heart";
                
                // 随机位置、大小、动画时长和延迟
                const left = Math.random() * 100 + "vw";
                const top = Math.random() * 100 + "vh";
                const size = Math.random() * 20 + 10 + "px";
                const duration = Math.random() * 15 + 10 + "s";
                const delay = Math.random() * 10 + "s";
                const opacity = Math.random() * 0.5 + 0.3;
                
                heart.style.left = left;
                heart.style.top = top;
                heart.style.width = size;
                heart.style.height = size;
                heart.style.animationDuration = duration;
                heart.style.animationDelay = delay;
                heart.style.background = HEART_COLOR;
                heart.style.opacity = opacity;
                heart.style.borderRadius = "0";
                
                // 伪元素颜色同步
                const style = document.createElement("style");
                style.innerHTML = `
                    .heart:nth-child(${i+3}):before,
                    .heart:nth-child(${i+3}):after {
                        background: ${HEART_COLOR} !important;
                    }
                `;
                document.head.appendChild(style);
                
                body.appendChild(heart);
            }
        }

        // 页面加载完成后生成爱心
        window.onload = createHearts;
    </script>
</body>
</html>
