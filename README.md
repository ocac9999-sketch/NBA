# 9999999999
9999999
<!DOCTYPE html>
<html lang="zh-Hant-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>專案執行成果與活動紀實報告</title>
    <style>
        :root {
            --primary-navy: #0f172a;      /* 深藍主色 */
            --secondary-navy: #1e293b;    /* 次要深藍 */
            --accent-gold: #c59b27;       /* 商務金 */
            --accent-gold-light: #fef9e7; /* 淺金底色 */
            --bg-light: #f8fafc;          /* 頁面背景灰白 */
            --text-dark: #1e293b;         /* 主要文字色 */
            --text-muted: #64748b;        /* 次要文字色 */
            --white: #ffffff;
            --border-color: #e2e8f0;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans TC", sans-serif;
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.7;
        }

        /* 頂部章節導覽列 */
        header {
            position: sticky;
            top: 0;
            z-index: 1000;
            background-color: var(--primary-navy);
            color: var(--white);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.15);
            border-bottom: 3px solid var(--accent-gold);
        }

        .nav-container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 1rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .brand {
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--accent-gold);
            letter-spacing: 1px;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 1.5rem;
        }

        nav a {
            color: var(--white);
            text-decoration: none;
            font-size: 0.95rem;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent-gold);
        }

        /* 主視覺 Hero 區塊 */
        .hero {
            background: linear-gradient(135deg, var(--primary-navy) 0%, var(--secondary-navy) 100%);
            color: var(--white);
            padding: 4.5rem 1.5rem;
            text-align: center;
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 2.25rem;
            margin-bottom: 1rem;
            letter-spacing: 1px;
        }

        .hero p {
            color: #cbd5e1;
            font-size: 1.1rem;
        }

        /* 內容容器 */
        main {
            max-width: 900px;
            margin: 2.5rem auto;
            padding: 0 1.5rem;
        }

        section {
            background: var(--white);
            border-radius: 8px;
            padding: 2.5rem;
            margin-bottom: 2.5rem;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
            border-top: 4px solid var(--primary-navy);
            scroll-margin-top: 80px;
        }

        h2 {
            color: var(--primary-navy);
            font-size: 1.5rem;
            margin-bottom: 1.25rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid var(--border-color);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        h2::before {
            content: "";
            display: inline-block;
            width: 6px;
            height: 22px;
            background-color: var(--accent-gold);
            border-radius: 2px;
        }

        /* 重點引言區塊 */
        blockquote {
            background-color: var(--accent-gold-light);
            border-left: 5px solid var(--accent-gold);
            padding: 1.25rem 1.5rem;
            margin: 1.5rem 0;
            border-radius: 0 6px 6px 0;
            font-size: 1.05rem;
            color: var(--primary-navy);
            font-weight: 500;
        }

        blockquote footer {
            margin-top: 0.5rem;
            font-size: 0.9rem;
            color: var(--text-muted);
            font-weight: normal;
        }

        /* 活動紀錄時間軸清單 */
        .timeline {
            list-style: none;
            position: relative;
            padding-left: 1.75rem;
            margin-top: 1.5rem;
        }

        .timeline::before {
            content: "";
            position: absolute;
            left: 6px;
            top: 6px;
            bottom: 6px;
            width: 2px;
            background-color: var(--accent-gold);
        }

        .timeline li {
            position: relative;
            margin-bottom: 1.75rem;
        }

        .timeline li:last-child {
            margin-bottom: 0;
        }

        .timeline li::before {
            content: "";
            position: absolute;
            left: -1.75rem;
            top: 6px;
            width: 14px;
            height: 14px;
            border-radius: 50%;
            background-color: var(--primary-navy);
            border: 3px solid var(--accent-gold);
        }

        .timeline-date {
            font-size: 0.85rem;
            font-weight: 700;
            color: var(--accent-gold);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .timeline-title {
            font-size: 1.15rem;
            font-weight: 700;
            color: var(--primary-navy);
            margin: 0.25rem 0;
        }

        .timeline-desc {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* 問卷回饋表單 */
        .form-group {
            margin-bottom: 1.25rem;
        }

        label {
            display: block;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--primary-navy);
        }

        input[type="text"],
        select,
        textarea {
            width: 100%;
            padding: 0.75rem 1rem;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            font-size: 1rem;
            font-family: inherit;
            transition: border-color 0.3s;
        }

        input[type="text"]:focus,
        select:focus,
        textarea:focus {
            outline: none;
            border-color: var(--accent-gold);
            box-shadow: 0 0 0 3px rgba(197, 155, 39, 0.15);
        }

        textarea {
            resize: vertical;
            min-height: 110px;
        }

        .btn-copy {
            background-color: var(--primary-navy);
            color: var(--accent-gold);
            border: 2px solid var(--accent-gold);
            padding: 0.85rem 1.75rem;
            font-size: 1rem;
            font-weight: 700;
            border-radius: 6px;
            cursor: pointer;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-copy:hover {
            background-color: var(--accent-gold);
            color: var(--primary-navy);
        }

        /* 操作成功 Toast 提示 */
        #toast {
            visibility: hidden;
            min-width: 260px;
            background-color: var(--primary-navy);
            color: var(--white);
            text-align: center;
            border-radius: 6px;
            padding: 1rem 1.5rem;
            position: fixed;
            z-index: 2000;
            left: 50%;
            bottom: 30px;
            transform: translateX(-50%);
            border-left: 5px solid var(--accent-gold);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
            font-weight: 500;
            opacity: 0;
            transition: opacity 0.3s, bottom 0.3s;
        }

        #toast.show {
            visibility: visible;
            opacity: 1;
            bottom: 45px;
        }

        /* 回到頂部按鈕 */
        #backToTop {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 45px;
            height: 45px;
            background-color: var(--primary-navy);
            color: var(--accent-gold);
            border: 2px solid var(--accent-gold);
            border-radius: 50%;
            font-size: 1.25rem;
            cursor: pointer;
            display: none;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            transition: all 0.3s;
            z-index: 999;
        }

        #backToTop:hover {
            background-color: var(--accent-gold);
            color: var(--primary-navy);
            transform: translateY(-3px);
        }

        footer.site-footer {
            text-align: center;
            padding: 2rem 1rem;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        @media (max-width: 640px) {
            .nav-container {
                flex-direction: column;
                gap: 0.75rem;
            }
            nav ul {
                gap: 1rem;
                font-size: 0.9rem;
            }
            .hero h1 {
                font-size: 1.75rem;
            }
            section {
                padding: 1.75rem 1.25rem;
            }
        }
    </style>
</head>
<body>

    <!-- 頂部章節導覽列 -->
    <header>
        <div class="nav-container">
            <div class="brand">REPORT 2026</div>
            <nav>
                <ul>
                    <li><a href="#summary">執行摘要</a></li>
                    <li><a href="#quotes">重點引言</a></li>
                    <li><a href="#timeline">活動紀錄</a></li>
                    <li><a href="#feedback">意見回饋</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- 報告主標題 -->
    <div class="hero">
        <div class="hero-content">
            <h1>年度專案執行成果與活動紀實</h1>
