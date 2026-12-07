<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NBA 籃球規則與賽事指南 | NBA Rules & Season Hub</title>
    
    <!-- SEO 與社群分享預覽標籤 (適合 GitHub Pages) -->
    <meta name="description" content="完整介紹 NBA 比賽核心規則、NBA 與 FIBA 國際籃球規則差異、全年度賽季結構與常見違例判罰速查。">
    <meta property="og:title" content="NBA 籃球規則與賽事指南">
    <meta property="og:description" content="一站式掌握 NBA 比賽規則、賽季時程與裁判手勢判罰說明。">
    <meta property="og:type" content="website">

    <!-- 內嵌 SVG 網頁圖示 (Favicon) -->
    <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://w3.org viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🏀</text></svg>">

    <style>
        :root {
            --nba-blue: #1D428A;
            --nba-red: #C8102E;
            --bg-dark: #0F1115;
            --bg-card: #181B22;
            --bg-hover: #222630;
            --text-main: #F3F4F6;
            --text-muted: #9CA3AF;
            --accent-gold: #FBBF24;
            --border-color: #2D333F;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Microsoft JhengHei", "PingFang TC", sans-serif;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            line-height: 1.65;
        }

        /* 頂部導覽列 */
        header {
            background: rgba(15, 17, 21, 0.9);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--border-color);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .nav-container {
            max-width: 1140px;
            margin: 0 auto;
            padding: 1rem 1.5rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 1.35rem;
            font-weight: 800;
            letter-spacing: 0.5px;
            color: #fff;
            text-decoration: none;
        }

        .brand-tag {
            background: linear-gradient(135deg, var(--nba-blue), var(--nba-red));
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 0.85rem;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 1.5rem;
        }

        nav a {
            color: var(--text-muted);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.95rem;
            transition: color 0.2s;
        }

        nav a:hover {
            color: #fff;
        }

        /* 主視覺區塊 */
        .hero {
            background: radial-gradient(circle at top right, rgba(29, 66, 138, 0.35), transparent 50%),
                        radial-gradient(circle at bottom left, rgba(200, 16, 46, 0.25), transparent 50%);
            padding: 5rem 1.5rem 4rem;
            text-align: center;
            border-bottom: 1px solid var(--border-color);
        }

        .hero h1 {
            font-size: clamp(2rem, 4vw, 3rem);
            font-weight: 800;
            margin-bottom: 1rem;
            letter-spacing: -0.5px;
        }

        .hero p {
            color: var(--text-muted);
            max-width: 650px;
            margin: 0 auto 2rem;
            font-size: 1.1rem;
        }

        .hero-btns {
            display: flex;
            justify-content: center;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .btn-primary {
            background-color: var(--nba-red);
            color: white;
            padding: 0.75rem 1.5rem;
            border-radius: 6px;
            text-decoration: none;
            font-weight: 600;
            transition: opacity 0.2s;
        }

        .btn-secondary {
            background-color: var(--bg-card);
            color: white;
            padding: 0.75rem 1.5rem;
            border-radius: 6px;
            text-decoration: none;
            font-weight: 600;
            border: 1px solid var(--border-color);
            transition: background-color 0.2s;
        }

        .btn-primary:hover { opacity: 0.9; }
        .btn-secondary:hover { background-color: var(--bg-hover); }

        /* 內容主容器 */
        main {
            max-width: 1140px;
            margin: 0 auto;
            padding: 3rem 1.5rem;
        }

        section {
            margin-bottom: 4.5rem;
            scroll-margin-top: 80px;
        }

        .section-header {
            margin-bottom: 1.75rem;
        }

        .section-header h2 {
            font-size: 1.75rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .section-header h2::before {
            content: "";
            display: inline-block;
            width: 6px;
            height: 26px;
            background: linear-gradient(to bottom, var(--nba-blue), var(--nba-red));
            border-radius: 3px;
        }

        .section-header p {
            color: var(--text-muted);
            margin-top: 0.3rem;
        }

        /* 卡片網格系統 */
        .grid-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 1.25rem;
        }

        .card {
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 10px;
            padding: 1.5rem;
            transition: transform 0.2s, border-color 0.2s;
        }

        .card:hover {
            transform: translateY(-4px);
            border-color: #4B5563;
        }

        .card-tag {
            display: inline-block;
            font-size: 0.75rem;
            font-weight: 700;
            text-transform: uppercase;
            padding: 3px 8px;
            border-radius: 4px;
            background-color: rgba(29, 66, 138, 0.4);
            color: #93C5FD;
            margin-bottom: 0.75rem;
        }

        .card h3 {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            color: #fff;
        }

        .card p {
            color: var(--text-muted);
            font-size: 0.95rem;
        }

        /* 規則對照表格 (NBA vs FIBA) */
        .table-wrapper {
            overflow-x: auto;
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 10px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
        }

        th, td {
            padding: 1rem 1.25rem;
            border-bottom: 1px solid var(--border-color);
        }

        th {
            background-color: rgba(255, 255, 255, 0.03);
            color: var(--accent-gold);
            font-weight: 700;
        }

        tr:last-child td {
            border-bottom: none;
        }

        /* 賽季時間軸 */
        .season-list {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .season-item {
            display: flex;
            gap: 1.5rem;
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            padding: 1.25rem 1.5rem;
            border-radius: 10px;
            align-items: flex-start;
        }

        .season-date {
            min-width: 130px;
            font-weight: 700;
            color: var(--accent-gold);
            background: rgba(251, 191, 36, 0.1);
            padding: 4px 10px;
            border-radius: 6px;
            text-align: center;
            font-size: 0.9rem;
        }

        /* 互動查詢器 */
        .lookup-container {
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 10px;
            padding: 1.5rem;
        }

        .tab-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem;
            margin-bottom: 1.25rem;
        }

        .tab-btn {
            background-color: var(--bg-dark);
            color: var(--text-muted);
            border: 1px solid var(--border-color);
            padding: 0.6rem 1.1rem;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.2s;
        }

        .tab-btn:hover {
            color: #fff;
            border-color: #6B7280;
        }

        .tab-btn.active {
            background-color: var(--nba-blue);
            color: #fff;
            border-color: var(--nba-blue);
        }

        .rule-output {
            background-color: var(--bg-dark);
            border-left: 4px solid var(--nba-red);
            padding: 1.25rem;
            border-radius: 0 8px 8px 0;
        }

        .rule-output h4 {
            font-size: 1.15rem;
            margin-bottom: 0.4rem;
            color: #fff;
        }

        .rule-output p {
            color: var(--text-muted);
        }

        /* 頁尾 */
        footer {
            border-top: 1px solid var(--border-color);
            padding: 2.5rem 1.5rem;
            text-align: center;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        footer a {
            color: #93C5FD;
            text-decoration: none;
        }

        @media (max-width: 640px) {
            nav ul { display: none; }
            .season-item { flex-direction: column; gap: 0.5rem; }
        }
    </style>
</head>
<body>

    <!-- 導覽列 -->
    <header>
        <div class="nav-container">
            <a href="#" class="brand">
                <span>🏀 NBA 規則與賽事中心</span>
                <span class="brand-tag">GUIDE</span>
            </a>
            <nav>
