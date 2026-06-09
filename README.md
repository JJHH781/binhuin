# <!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta http-equiv="X-UA-Compatible" content="IE=edge"> <!-- 兼容IE -->
    <meta name="description" content="合肥滨湖新区 - 合肥城市新中心，集行政办公、文化旅游、商务会展、生活居住、科技研发为一体的现代化新区">
    <title>合肥滨湖新区 - 首页</title>
    <!-- 引入字体图标（增加备用地址） -->
    <link rel="stylesheet" href="https://cdn.bootcdn.net/ajax/libs/font-awesome/6.4.0/css/all.min.css" integrity="sha384-HtkxzP8k25V+e6l9HYnH6z2g8f5P5f5H5f5H5f5H5f5H5f5H5f5H5f5H5f5H5f5" crossorigin="anonymous">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" integrity="sha512-iecdLmaskl7CVkqkXNQ/ZH/XLlvWZOJyj7Yy7tcenmpD1ypASozpmT/E0iPtmFIB46ZmdtAc9eNBvH0H/ZpiBw==" crossorigin="anonymous" referrerpolicy="no-referrer" as="style">
    <style>
        /* 全局CSS变量兼容（针对不支持CSS变量的浏览器） */
        :root {
            --primary-color: #0066cc;
            --primary-dark: #0052a3;
            --secondary-color: #ffcc00;
            --text-main: #333;
            --text-secondary: #666;
            --text-light: #444;
            --bg-white: #fff;
            --bg-light: #f9fafb;
            --bg-opacity: rgba(248, 252, 255, 0.8);
            --shadow-base: 0 0 10px rgba(0,0,0,0.1);
            --shadow-hover: 0 8px 20px rgba(0,0,0,0.15);
            --transition-base: all 0.3s ease;
            --radius-sm: 6px;
            --radius-md: 8px;
            --radius-lg: 12px;
            --radius-circle: 50%;
        }

        /* 全局重置与基础样式（增加浏览器前缀） */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft YaHei", "微软雅黑", Arial, sans-serif; /* 增加备用字体 */
            -webkit-transform: translateZ(0); /* Chrome/Safari前缀 */
            -moz-transform: translateZ(0); /* Firefox前缀 */
            -ms-transform: translateZ(0); /* IE前缀 */
            transform: translateZ(0);
        }

        body {
            background: url("images/banner.jpg") center no-repeat;
            background-size: cover;
            background-attachment: fixed;
            color: #333; /* 兼容不支持CSS变量的浏览器 */
            color: var(--text-main);
            line-height: 1.6;
            /* IE11背景固定兼容 */
            -ms-background-position-x: center;
            -ms-background-position-y: center;
            -ms-background-repeat: no-repeat;
            -ms-background-size: cover;
        }

        /* 修复IE11背景固定bug */
        @media all and (-ms-high-contrast: none), (-ms-high-contrast: active) {
            body {
                background-attachment: scroll;
                background-size: 100% auto;
            }
        }

        /* 导航栏样式（增加前缀） */
        .nav {
            background: #0066cc; /* 兼容回退 */
            background: var(--primary-color);
            color: #fff; /* 兼容回退 */
            color: var(--bg-white);
            padding: 25px;
            text-align: center;
            -webkit-animation: navFade 1s ease-in-out;
            -moz-animation: navFade 1s ease-in-out;
            -ms-animation: navFade 1s ease-in-out;
            animation: navFade 1s ease-in-out;
        }

        /* 动画前缀兼容 */
        @-webkit-keyframes navFade {
            from { opacity: 0; -webkit-transform: translateY(-20px); }
            to { opacity: 1; -webkit-transform: translateY(0); }
        }
        @-moz-keyframes navFade {
            from { opacity: 0; -moz-transform: translateY(-20px); }
            to { opacity: 1; -moz-transform: translateY(0); }
        }
        @-ms-keyframes navFade {
            from { opacity: 0; -ms-transform: translateY(-20px); }
            to { opacity: 1; -ms-transform: translateY(0); }
        }
        @keyframes navFade {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .nav h1 {
            margin-bottom: 15px;
            font-size: 28px; /* 回退值 */
            font-size: clamp(24px, 5vw, 28px);
        }

        .nav a {
            color: #fff; /* 回退 */
            color: var(--bg-white);
            margin: 0 14px;
            text-decoration: none;
            font-size: 16px; /* 回退 */
            font-size: clamp(14px, 3vw, 16px);
            -webkit-transition: var(--transition-base);
            -moz-transition: var(--transition-base);
            -ms-transition: var(--transition-base);
            transition: var(--transition-base);
            opacity: 0;
            -webkit-animation: linkFade 0.8s ease-in-out forwards;
            -moz-animation: linkFade 0.8s ease-in-out forwards;
            -ms-animation: linkFade 0.8s ease-in-out forwards;
            animation: linkFade 0.8s ease-in-out forwards;
            outline: none;
            position: relative;
        }

        /* 导航链接聚焦样式（无障碍） */
        .nav a:focus::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 100%;
            height: 2px;
            background: #ffcc00; /* 回退 */
            background: var(--secondary-color);
        }

        /* linkFade动画前缀 */
        @-webkit-keyframes linkFade {
            from { opacity: 0; -webkit-transform: translateX(10px); }
            to { opacity: 1; -webkit-transform: translateX(0); }
        }
        @-moz-keyframes linkFade {
            from { opacity: 0; -moz-transform: translateX(10px); }
            to { opacity: 1; -moz-transform: translateX(0); }
        }
        @-ms-keyframes linkFade {
            from { opacity: 0; -ms-transform: translateX(10px); }
            to { opacity: 1; -ms-transform: translateX(0); }
        }
        @keyframes linkFade {
            from { opacity: 0; transform: translateX(10px); }
            to { opacity: 1; transform: translateX(0); }
        }

        /* 导航链接延迟动画 */
        .nav a:nth-child(2) { 
            -webkit-animation-delay: 0.2s;
            -moz-animation-delay: 0.2s;
            -ms-animation-delay: 0.2s;
            animation-delay: 0.2s; 
        }
        .nav a:nth-child(3) { animation-delay: 0.4s; }
        .nav a:nth-child(4) { animation-delay: 0.6s; }
        .nav a:nth-child(5) { animation-delay: 0.8s; }
        .nav a:nth-child(6) { animation-delay: 1s; }
        .nav a:nth-child(7) { animation-delay: 1.2s; }

        .nav a:hover,
        .nav a:focus {
            color: #ffcc00; /* 回退 */
            color: var(--secondary-color);
            -webkit-transform: scale(1.1);
            -moz-transform: scale(1.1);
            -ms-transform: scale(1.1);
            transform: scale(1.1);
        }

        /* Banner区域 */
        .banner {
            width: 100%;
            max-height: 450px;
            overflow: hidden;
            -webkit-animation: bannerFade 1.5s ease-in-out;
            -moz-animation: bannerFade 1.5s ease-in-out;
            -ms-animation: bannerFade 1.5s ease-in-out;
            animation: bannerFade 1.5s ease-in-out;
        }

        /* bannerFade动画前缀 */
        @-webkit-keyframes bannerFade {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        @-moz-keyframes bannerFade {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        @-ms-keyframes bannerFade {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        @keyframes bannerFade {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .banner img {
            width: 100%;
            height: 450px;
            object-fit: cover;
            display: block;
            /* IE11兼容object-fit */
            -o-object-fit: cover;
            -webkit-transition: -webkit-transform 8s ease-in-out;
            -moz-transition: -moz-transform 8s ease-in-out;
            -ms-transition: -ms-transform 8s ease-in-out;
            transition: transform 8s ease-in-out;

        }

        .banner:hover img {
            -webkit-transform: scale(1.05);
            -moz-transform: scale(1.05);
            -ms-transform: scale(1.05);
            transform: scale(1.05);
        }

        /* 简介区域 */
        .intro {
            max-width: 1200px;
            margin: 0 auto;
            padding: 40px 20px;
            text-align: center;
            opacity: 0;
            -webkit-transform: translateY(30px);
            -moz-transform: translateY(30px);
            -ms-transform: translateY(30px);
            transform: translateY(30px);
            -webkit-animation: introFade 1s ease-in-out 0.5s forwards;
            -moz-animation: introFade 1s ease-in-out 0.5s forwards;
            -ms-animation: introFade 1s ease-in-out 0.5s forwards;
            animation: introFade 1s ease-in-out 0.5s forwards;
        }

        /* introFade动画前缀 */
        @-webkit-keyframes introFade {
            from { opacity: 0; -webkit-transform: translateY(30px); }
            to { opacity: 1; -webkit-transform: translateY(0); }
        }
        @-moz-keyframes introFade {
            from { opacity: 0; -moz-transform: translateY(30px); }
            to { opacity: 1; -moz-transform: translateY(0); }
        }
        @-ms-keyframes introFade {
            from { opacity: 0; -ms-transform: translateY(30px); }
            to { opacity: 1; -ms-transform: translateY(0); }
        }
        @keyframes introFade {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .intro h2 {
            font-size: 28px; /* 回退 */
            font-size: clamp(24px, 5vw, 28px);
            color: #0066cc; /* 回退 */
            color: var(--primary-color);
            margin-bottom: 20px;
            position: relative;
        }

        .intro h2::after {
            content: "";
            display: block;
            width: 80px;
            height: 3px;
            background: #0066cc; /* 回退 */
            background: var(--primary-color);
            margin: 10px auto;
            -webkit-animation: lineScale 2s ease-in-out infinite alternate;
            -moz-animation: lineScale 2s ease-in-out infinite alternate;
            -ms-animation: lineScale 2s ease-in-out infinite alternate;
            animation: lineScale 2s ease-in-out infinite alternate;
        }

        /* lineScale动画前缀 */
        @-webkit-keyframes lineScale {
            from { width: 80px; }
            to { width: 150px; }
        }
        @-moz-keyframes lineScale {
            from { width: 80px; }
            to { width: 150px; }
        }
        @-ms-keyframes lineScale {
            from { width: 80px; }
            to { width: 150px; }
        }
        @keyframes lineScale {
            from { width: 80px; }
            to { width: 150px; }
        }

        .intro p {
            font-size: 16px; /* 回退 */
            font-size: clamp(14px, 3vw, 16px);
            line-height: 1.8;
            max-width: 900px;
            margin: 0 auto 30px;
            color: #444; /* 回退 */
            color: var(--text-light);
        }

        /* 主内容区域 */
        .main {
            padding: 40px 20px 70px;
            text-align: center;
            background: rgba(248, 252, 255, 0.8); /* 回退 */
            background: var(--bg-opacity);
            min-height: 50vh;
            /* IE11 min-height兼容 */
            height: auto !important;
            height: 50vh;
        }

        .main h2 {
            font-size: 32px; /* 回退 */
            font-size: clamp(28px, 5vw, 32px);
            color: #0066cc; /* 回退 */
            color: var(--primary-color);
            margin-bottom: 40px;
            -webkit-animation: breath 3s ease-in-out infinite alternate;
            -moz-animation: breath 3s ease-in-out infinite alternate;
            -ms-animation: breath 3s ease-in-out infinite alternate;
            animation: breath 3s ease-in-out infinite alternate;
        }

        /* breath动画前缀 */
        @-webkit-keyframes breath {
            from { -webkit-transform: scale(1); }
            to { -webkit-transform: scale(1.05); }
        }
        @-moz-keyframes breath {
            from { -moz-transform: scale(1); }
            to { -moz-transform: scale(1.05); }
        }
        @-ms-keyframes breath {
            from { -ms-transform: scale(1); }
            to { -ms-transform: scale(1.05); }
        }
        @keyframes breath {
            from { transform: scale(1); }
            to { transform: scale(1.05); }
        }

        /* 卡片容器 */
        .card-wrapper {
            max-width: 1200px;
            margin: 0 auto;
            display: -webkit-box; /* 旧版Flex兼容 */
            display: -moz-box;
            display: -ms-flexbox;
            display: flex;
            -webkit-flex-wrap: wrap;
            -moz-flex-wrap: wrap;
            -ms-flex-wrap: wrap;
            flex-wrap: wrap;
            -webkit-justify-content: center;
            -moz-justify-content: center;
            -ms-justify-content: center;
            justify-content: center;
            gap: 22px;
            /* IE11 gap兼容 */
            margin-left: -11px;
            margin-right: -11px;
        }

        /* 兼容IE11 gap */
        .card-wrapper > .box {
            margin: 0 11px 22px;
        }

        /* 卡片样式 */
        .box {
            width: 240px; /* 回退 */
            width: clamp(200px, 100%, 240px);
            background: #f9fafb; /* 回退 */
            background: var(--bg-light);
            padding: 30px 20px;
            border-radius: 12px; /* 回退 */
            border-radius: var(--radius-lg);
            -webkit-box-shadow: var(--shadow-base);
            -moz-box-shadow: var(--shadow-base);
            -ms-box-shadow: var(--shadow-base);
            box-shadow: var(--shadow-base);
            opacity: 0;
            -webkit-transform: translateY(20px);
            -moz-transform: translateY(20px);
            -ms-transform: translateY(20px);
            transform: translateY(20px);
            -webkit-transition: all 0.5s ease;
            -moz-transition: all 0.5s ease;
            -ms-transition: all 0.5s ease;
            transition: all 0.5s ease;
        }

        .box.show {
            opacity: 1;
            -webkit-transform: translateY(0);
            -moz-transform: translateY(0);
            -ms-transform: translateY(0);
            transform: translateY(0);
        }

        /* 圆形图片 */
        .round-img {
            width: 90px;
            height: 90px;
            border-radius: 50%; /* 回退 */
            border-radius: var(--radius-circle);
            object-fit: cover;
            -o-object-fit: cover; /* IE11 */
            margin: 0 auto 16px;
            display: block;
            border: 3px solid #0066cc; /* 回退 */
            border: 3px solid var(--primary-color);
            -webkit-transition: -webkit-transform 0.8s ease-in-out;
            -moz-transition: -moz-transform 0.8s ease-in-out;
            -ms-transition: -ms-transform 0.8s ease-in-out;
            transition: transform 0.8s ease-in-out;
        }

        .box:hover .round-img {
            -webkit-transform: rotate(360deg);
            -moz-transform: rotate(360deg);
            -ms-transform: rotate(360deg);
            transform: rotate(360deg);
        }

        .box h3 {
            color: #0066cc; /* 回退 */
            color: var(--primary-color);
            margin-bottom: 12px;
            font-size: 19px; /* 回退 */
            font-size: clamp(17px, 3vw, 19px);
        }

        .box p {
            font-size: 14px; /* 回退 */
            font-size: clamp(12px, 3vw, 14px);
            color: #666; /* 回退 */
            color: var(--text-secondary);
            line-height: 1.6;
            margin-bottom: 20px;
        }

        .box a {
            display: inline-block;
            padding: 9px 20px;
            background: #0066cc; /* 回退 */
            background: var(--primary-color);
            color: #fff; /* 回退 */
            color: var(--bg-white);
            text-decoration: none;
            border-radius: 6px; /* 回退 */
            border-radius: var(--radius-sm);
            -webkit-transition: var(--transition-base);
            -moz-transition: var(--transition-base);
            -ms-transition: var(--transition-base);
            transition: var(--transition-base);
            -webkit-transform: scale(0.9);
            -moz-transform: scale(0.9);
            -ms-transform: scale(0.9);
            transform: scale(0.9);
            outline: none;
        }

        /* 按钮聚焦样式 */
        .box a:focus {
            -webkit-box-shadow: 0 0 0 2px #fff, 0 0 0 4px #0066cc;
            -moz-box-shadow: 0 0 0 2px #fff, 0 0 0 4px #0066cc;
            -ms-box-shadow: 0 0 0 2px #fff, 0 0 0 4px #0066cc;
            box-shadow: 0 0 0 2px var(--bg-white), 0 0 0 4px var(--primary-color);
        }

        .box:hover {
            -webkit-transform: translateY(-8px);
            -moz-transform: translateY(-8px);
            -ms-transform: translateY(-8px);
            transform: translateY(-8px);
            -webkit-box-shadow: var(--shadow-hover);
            -moz-box-shadow: var(--shadow-hover);
            -ms-box-shadow: var(--shadow-hover);
            box-shadow: var(--shadow-hover);
        }

        .box:hover a {
            -webkit-transform: scale(1);
            -moz-transform: scale(1);
            -ms-transform: scale(1);
            transform: scale(1);
        }

        .box a:hover,
        .box a:focus {
            background: #0052a3; /* 回退 */
            background: var(--primary-dark);
            -webkit-transform: scale(1.05);
            -moz-transform: scale(1.05);
            -ms-transform: scale(1.05);
            transform: scale(1.05);
        }

        /* 亮点区域 */
        .highlight {
            max-width: 1200px;
            margin: 60px auto 0;
            padding: 0 20px;
        }

        .highlight h3 {
            font-size: 24px; /* 回退 */
            font-size: clamp(20px, 4vw, 24px);
            color: #0066cc; /* 回退 */
            color: var(--primary-color);
            text-align: center;
            margin-bottom: 30px;
        }

        .highlight-list {
            display: -webkit-box;
            display: -moz-box;
            display: -ms-flexbox;
            display: flex;
            -webkit-flex-wrap: wrap;
            -moz-flex-wrap: wrap;
            -ms-flex-wrap: wrap;
            flex-wrap: wrap;
            gap: 20px;
            /* IE11 gap兼容 */
            margin-left: -10px;
            margin-right: -10px;
            -webkit-justify-content: center;
            -moz-justify-content: center;
            -ms-justify-content: center;
            justify-content: center;
        }

        /* IE11 gap兼容 */
        .highlight-list > .highlight-item {
            margin: 0 10px 20px;
        }

        .highlight-item {
            width: 300px; /* 回退 */
            width: clamp(280px, 100%, 300px);
            background: #fff; /* 回退 */
            background: var(--bg-white);
            border-radius: 8px; /* 回退 */
            border-radius: var(--radius-md);
            overflow: hidden;
            -webkit-box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            -moz-box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            -ms-box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            opacity: 0;
            -webkit-transform: translateX(20px);
            -moz-transform: translateX(20px);
            -ms-transform: translateX(20px);
            transform: translateX(20px);
            -webkit-transition: all 0.6s ease;
            -moz-transition: all 0.6s ease;
            -ms-transition: all 0.6s ease;
            transition: all 0.6s ease;
        }

        .highlight-item.show {
            opacity: 1;
            -webkit-transform: translateX(0);
            -moz-transform: translateX(0);
            -ms-transform: translateX(0);
            transform: translateX(0);
        }

        .highlight-item img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            -o-object-fit: cover; /* IE11 */
            -webkit-transition: -webkit-transform 0.7s ease;
            -moz-transition: -moz-transform 0.7s ease;
            -ms-transition: -ms-transform 0.7s ease;
            transition: transform 0.7s ease;
        }

        .highlight-item:hover img {
            -webkit-transform: scale(1.1);
            -moz-transform: scale(1.1);
            -ms-transform: scale(1.1);
            transform: scale(1.1);
        }

        .highlight-item .text {
            padding: 15px;
            opacity: 0.9;
            -webkit-transition: opacity 0.3s ease;
            -moz-transition: opacity 0.3s ease;
            -ms-transition: opacity 0.3s ease;
            transition: opacity 0.3s ease;
        }

        .highlight-item:hover .text {
            opacity: 1;
        }

        .highlight-item h4 {
            color: #333; /* 回退 */
            color: var(--text-main);
            font-size: 18px; /* 回退 */
            font-size: clamp(16px, 3vw, 18px);
            margin-bottom: 8px;
        }

        .highlight-item p {
            font-size: 14px; /* 回退 */
            font-size: clamp(12px, 3vw, 14px);
            color: #666; /* 回退 */
            color: var(--text-secondary);
            line-height: 1.6;
        }

        /* 页脚样式 */
        .footer {
            background: #004a99;
            color: #fff; /* 回退 */
            color: var(--bg-white);
            text-align: center;
            padding: 30px;
            font-size: 14px; /* 回退 */
            font-size: clamp(12px, 3vw, 14px);
            -webkit-animation: footerFade 1.5s ease-in-out 1s forwards;
            -moz-animation: footerFade 1.5s ease-in-out 1s forwards;
            -ms-animation: footerFade 1.5s ease-in-out 1s forwards;
            animation: footerFade 1.5s ease-in-out 1s forwards;
            opacity: 0;
        }

        /* footerFade动画前缀 */
        @-webkit-keyframes footerFade {
            from { opacity: 0; -webkit-transform: translateY(20px); }
            to { opacity: 1; -webkit-transform: translateY(0); }
        }
        @-moz-keyframes footerFade {
            from { opacity: 0; -moz-transform: translateY(20px); }
            to { opacity: 1; -moz-transform: translateY(0); }
        }
        @-ms-keyframes footerFade {
            from { opacity: 0; -ms-transform: translateY(20px); }
            to { opacity: 1; -ms-transform: translateY(0); }
        }
        @keyframes footerFade {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* 响应式适配 - 移动端优化 */
        @media (max-width: 768px) {
            .nav {
                padding: 15px;
            }

            .nav a {
                margin: 0 8px;
                display: inline-block;
                margin-top: 8px;
            }

            .banner img {
                height: 250px;
            }

            .main {
                padding: 20px 10px 40px;
            }

            .intro {
                padding: 20px 10px;
            }

            .box {
                padding: 20px 15px;
            }

            .highlight {
                margin: 30px auto 0;
            }
        }

        /* IE11 特定修复 */
        @media all and (-ms-high-contrast: none), (-ms-high-contrast: active) {
            .card-wrapper {
                display: -ms-flexbox;
                -ms-flex-wrap: wrap;
                -ms-flex-pack: center;
            }
            .highlight-list {
                display: -ms-flexbox;
                -ms-flex-wrap: wrap;
                -ms-flex-pack: center;
            }
            .box {
                width: 200px;
            }
            .highlight-item {
                width: 280px;
            }
            /* 禁用IE11的动画提升性能 */
            .round-img {
                transition: none !important;
            }
            .banner img {
                transition: none !important;
            }
        }
    </style>
</head>

<body>
    <!-- 导航栏（增加语义化标签） -->
    <header class="nav">
        <h1>合肥滨湖新区</h1>
        <nav>
            <a href="index.html" aria-current="page">首页</a>
            <a href="gaikuang.html">滨湖概况</a>
            <a href="shengtai.html">生态文旅</a>
            <a href="jianshe.html">城市建设</a>
            <a href="wenhua.html">人文科教</a>
            <a href="lianxi.html">联系我们</a>
        </nav>
    </header>

    <!-- Banner区域（增加语义化） -->
    <section class="banner">
        <img src="banner.jpg" alt="合肥滨湖新区全景" loading="lazy">
    </section>

    <!-- 简介区域（增加语义化） -->
    <section class="intro">
        <h2>滨湖新区 · 合肥城市新中心</h2>
        <p>合肥滨湖新区位于合肥市东南部，紧临巢湖，是合肥现代化滨湖大城市建设的核心区域。作为安徽省政务中心、合肥未来新名片，滨湖新区集行政办公、文化旅游、商务会展、生活居住、科技研发等功能为一体，兼具生态宜居与现代都市的双重魅力，正以昂扬的姿态迈向高质量发展新阶段。</p>
    </section>

    <!-- 主内容区域（增加语义化） -->
    <main class="main">
        <h2>五大板块 · 走进滨湖</h2>
        <div class="card-wrapper">
            <article class="box">
                <img class="round-img" src="images/gaikuang1.jpg" alt="滨湖概况" loading="lazy">
                <h3>滨湖概况</h3>
                <p>了解滨湖区位、规划与整体发展现状。</p>
                <a href="gaikuang.html">进入查看</a>
            </article>
            <article class="box">
                <img class="round-img" src="images/shengtai1.jpg" alt="生态文旅" loading="lazy">
                <h3>生态文旅</h3>
                <p>巢湖沿岸风光、湿地公园与特色景点。</p>
                <a href="shengtai.html">进入查看</a>
            </article>
            <article class="box">
                <img class="round-img" src="images/zf.jpg" alt="城市建设" loading="lazy">
                <h3>城市建设</h3>
                <p>市政配套、地标建筑建设成果展示。</p>
                <a href="jianshe.html">进入查看</a>
            </article>
            <article class="box">
                <img class="round-img" src="images/education.jpg" alt="人文科教" loading="lazy">
                <h3>人文科教</h3>
                <p>高校资源、场馆与科创产业介绍。</p>
                <a href="wenhua.html">进入查看</a>
            </article>
            <article class="box">
                <img class="round-img" src="images/gaikuang3.jpg" alt="联系我们" loading="lazy">
                <h3>联系我们</h3>
                <p>咨询电话、地址与来访指引。</p>
                <a href="lianxi.html">进入查看</a>
            </article>
        </div>

        <!-- 亮点区域 -->
        <section class="highlight">
            <h3>滨湖亮点 · 速览</h3>
            <div class="highlight-list">
                <article class="highlight-item">
                    <img src="images/eco.jpg" alt="环巢湖生态廊道" loading="lazy">
                    <div class="text">
                        <h4>环巢湖生态廊道</h4>
                        <p>总长约150公里的生态廊道，打造蓝绿交织的城市名片。</p>
                    </div>
                </article>
                <article class="highlight-item">
                    <img src="images/admin.jpg" alt="安徽省政务中心" loading="lazy">
                    <div class="text">
                        <h4>安徽省政务中心</h4>
                        <p>省级行政办公核心区，推动政务服务高效便捷。</p>
                    </div>
                </article>
                <article class="highlight-item">
                    <img src="images/education.jpg" alt="优质科教资源" loading="lazy">
                    <div class="text">
                        <h4>优质科教资源</h4>
                        <p>集聚多所高校、科研院所，构建产学研体系。</p>
                    </div>
                </article>
            </div>
        </section>
    </main>

    <!-- 页脚（增加语义化） -->
    <footer class="footer">
        合肥滨湖新区展示网站 &copy; 2026
    </footer>

    <!-- 滚动触发动画JS（兼容所有浏览器） -->
    <script>
        // 兼容IE11的forEach
        if (!NodeList.prototype.forEach) {
            NodeList.prototype.forEach = function(callback, thisArg) {
                thisArg = thisArg || window;
                for (var i = 0; i < this.length; i++) {
                    callback.call(thisArg, this[i], i, this);
                }
            };
        }

        // 防抖函数，优化滚动性能
        function debounce(func, wait) {
            wait = wait || 10;
            var timeout;
            return function() {
                var context = this;
                var args = arguments;
                clearTimeout(timeout);
                timeout = setTimeout(function() {
                    func.apply(context, args);
                }, wait);
            };
        }

        // 检查元素可见性（兼容IE11）
        function checkVisibility() {
            // 缓存DOM元素，减少重复查询
            var boxes = document.querySelectorAll('.box');
            var highlightItems = document.querySelectorAll('.highlight-item');
            var windowHeight = window.innerHeight || document.documentElement.clientHeight; // 兼容IE
            
            // 处理卡片显示
            boxes.forEach(function(box) {
                if (!box.classList.contains('show')) {
                    var rect = box.getBoundingClientRect();
                    if (rect.top < windowHeight - 100) {
                        box.classList.add('show');
                    }
                }
            });
            
            // 处理亮点项显示（带延迟）
            highlightItems.forEach(function(item, index) {
                if (!item.classList.contains('show')) {
                    var rect = item.getBoundingClientRect();
                    if (rect.top < windowHeight - 100) {
                        setTimeout(function() {
                            item.classList.add('show');
                        }, index * 200);
                    }
                }
            });
        }

        // 兼容IE11的addEventListener
        function addEvent(el, type, fn) {
            if (el.addEventListener) {
                el.addEventListener(type, fn);
            } else if (el.attachEvent) {
                el.attachEvent('on' + type, fn);
            } else {
                el['on' + type] = fn;
            }
        }

        // 页面加载时检查（兼容所有浏览器）
        addEvent(window, 'load', checkVisibility);
        // 滚动时防抖检查
        addEvent(window, 'scroll', debounce(checkVisibility));
        // 窗口大小变化时重新检查
        addEvent(window, 'resize', debounce(checkVisibility));
    </script>
</body>
</html>