# one-piece-site
<!DOCTYPE html>


<html lang="ru">

<head>
    <meta name="google-site-verification" content="ExYEUmeFtqckM-TjfxvrznTl8-gRW9b-NhcD_i-jb4c" />
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Grand Line — One Piece Encyclopedia</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap');

        :root {
            --bg: #080d17;
            --panel: #111c2e;
            --panel2: #172740;
            --gold: #ffc247;
            --text: #f2f5fb;
            --muted: #91a1b9;
            --line: #283952
        }

        * {
            box-sizing: border-box
        }

        body {
            margin: 0;
            background: var(--bg);
            color: var(--text);
            font-family: Montserrat, Arial, sans-serif
        }

        button,
        input,
        select {
            font: inherit
        }

        button {
            cursor: pointer
        }

        .topbar {
            height: 70px;
            position: sticky;
            top: 0;
            z-index: 20;
            background: #0b1321;
            border-bottom: 1px solid var(--line);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 4%
        }

        .logo {
            font-size: 22px;
            font-weight: 900;
            color: var(--gold);
            letter-spacing: 1px
        }

        .logo span {
            color: white
        }

        .top-actions {
            display: flex;
            gap: 8px
        }

        .btn {
            background: var(--panel2);
            border: 1px solid var(--line);
            color: white;
            padding: 10px 13px;
            border-radius: 9px
        }

        .btn:hover {
            border-color: var(--gold)
        }

        .layout {
            display: grid;
            grid-template-columns: 235px 1fr;
            min-height: calc(100vh - 70px)
        }

        .sidebar {
            position: sticky;
            top: 70px;
            height: calc(100vh - 70px);
            overflow: auto;
            background: #0b1321;
            border-right: 1px solid var(--line);
            padding: 18px 12px
        }

        .nav-label {
            font-size: 10px;
            letter-spacing: 2px;
            color: #667993;
            font-weight: 800;
            margin: 20px 10px 8px
        }

        .nav-btn {
            display: block;
            width: 100%;
            padding: 12px 11px;
            text-align: left;
            border: 0;
            border-radius: 9px;
            background: transparent;
            color: #aab8ca;
            font-weight: 600;
            font-size: 12px;
            margin: 3px 0
        }

        .nav-btn:hover,
        .nav-btn.active {
            background: #1b2b43;
            color: white
        }

        .nav-btn.active {
            box-shadow: inset 3px 0 var(--gold)
        }

        .nav-btn span {
            display: inline-block;
            width: 25px;
            color: var(--gold)
        }

        main {
            padding: 28px 4%;
            min-width: 0
        }

        .hero {
            min-height: 320px;
            border-radius: 20px;
            overflow: hidden;
            padding: 40px;
            display: flex;
            align-items: center;
            background: linear-gradient(90deg, #070d19f5, #070d1980), url('https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=1600&q=85') center/cover
        }

        .hero-content {
            max-width: 620px
        }

        .eyebrow {
            font-size: 10px;
            color: var(--gold);
            font-weight: 800;
            letter-spacing: 3px
        }

        .hero h1 {
            font-size: clamp(34px, 5vw, 60px);
            line-height: 1.04;
            margin: 14px 0
        }

        .hero p {
            font-size: 13px;
            color: #c1cada;
            line-height: 1.8
        }

        .gold-btn {
            background: var(--gold);
            color: #17130a;
            border: 0;
            border-radius: 9px;
            padding: 13px 18px;
            font-weight: 900
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            margin: 20px 0 32px
        }

        .stat {
            background: var(--panel);
            border: 1px solid var(--line);
            border-radius: 13px;
            padding: 16px
        }

        .stat strong {
            display: block;
            color: var(--gold);
            font-size: 25px
        }

        .stat span {
            font-size: 10px;
            color: var(--muted)
        }

        .section-head {
            display: flex;
            justify-content: space-between;
            align-items: end;
            gap: 12px;
            margin: 28px 0 16px
        }

        .section-head h2 {
            margin: 0;
            font-size: 24px
        }

        .section-head p {
            margin: 6px 0 0;
            color: var(--muted);
            font-size: 11px
        }

        .toolbar {
            display: flex;
            gap: 9px;
            flex-wrap: wrap;
            margin: 18px 0
        }

        .search,
        .select {
            background: var(--panel);
            border: 1px solid var(--line);
            border-radius: 9px;
            padding: 12px;
            color: white;
            outline: none
        }

        .search {
            flex: 1;
            min-width: 180px
        }

        .search:focus,
        .select:focus {
            border-color: var(--gold)
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(190px, 1fr));
            gap: 15px
        }

        .card {
            background: var(--panel);
            border: 1px solid var(--line);
            border-radius: 14px;
            overflow: hidden;
            cursor: pointer;
            transition: .2s;
            min-width: 0
        }

        .card:hover {
            transform: translateY(-4px);
            border-color: #b78d3c;
            box-shadow: 0 12px 28px #0005
        }

        .visual {
            height: 215px;
            position: relative;
            overflow: hidden;
            background: linear-gradient(140deg, #1b2d49, #0b1423);
            display: flex;
            align-items: center;
            justify-content: center
        }

        .visual:before {
            content: "";
            position: absolute;
            inset: -15px;
            background-image: var(--photo);
            background-size: cover;
            background-position: center;
            filter: blur(19px) brightness(.42);
            transform: scale(1.15)
        }

        .visual img.main-img {
            position: relative;
            z-index: 1;
            width: 100%;
            height: 100%;
            object-fit: contain;
            padding: 7px;
            filter: drop-shadow(0 8px 12px #0008)
        }

        .visual.cover img.main-img {
            object-fit: cover;
            padding: 0
        }

        .no-image {
            position: relative;
            z-index: 1;
            color: #8192a9;
            font-size: 11px;
            text-align: center;
            padding: 18px
        }

        .tag {
            position: absolute;
            z-index: 3;
            top: 9px;
            left: 9px;
            background: #080d17dc;
            border: 1px solid #ffffff24;
            border-radius: 6px;
            padding: 6px 8px;
            font-size: 9px;
            color: var(--gold);
            font-weight: 800
        }

        .heart {
            position: absolute;
            z-index: 4;
            right: 9px;
            top: 8px;
            width: 32px;
            height: 32px;
            border-radius: 50%;
            border: 1px solid #ffffff30;
            background: #080d17dc;
            color: white
        }

        .heart.saved {
            color: #ff7373
        }

        .card-body {
            padding: 13px
        }

        .card-title {
            font-size: 13px;
            line-height: 1.4;
            margin: 0 0 7px;
            font-weight: 800
        }

        .card-desc {
            font-size: 10px;
            color: var(--muted);
            line-height: 1.6;
            min-height: 32px
        }

        .card-meta {
            font-size: 9px;
            color: var(--gold);
            font-weight: 800;
            margin-top: 10px
        }

        .featured {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 12px
        }

        .feature {
            background: var(--panel);
            border: 1px solid var(--line);
            border-radius: 11px;
            overflow: hidden;
            cursor: pointer
        }

        .feature img {
            width: 100%;
            height: 150px;
            object-fit: contain;
            background: #172740
        }

        .feature div {
            padding: 10px;
            font-size: 11px;
            font-weight: 800
        }

        .loading,
        .empty {
            padding: 42px 18px;
            text-align: center;
            color: var(--muted);
            background: var(--panel);
            border: 1px solid var(--line);
            border-radius: 13px
        }

        .spinner {
            width: 28px;
            height: 28px;
            border: 3px solid #263750;
            border-top-color: var(--gold);
            border-radius: 50%;
            animation: spin .8s linear infinite;
            margin: 0 auto 13px
        }

        @keyframes spin {
            to {
                transform: rotate(360deg)
            }
        }

        .pagination {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 7px;
            margin: 25px 0;
            flex-wrap: wrap
        }

        .page-btn {
            background: var(--panel);
            border: 1px solid var(--line);
            color: white;
            border-radius: 7px;
            padding: 9px 12px
        }

        .page-btn.active {
            background: var(--gold);
            color: #17130a
        }

        .modal {
            position: fixed;
            inset: 0;
            z-index: 50;
            background: #03070de8;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 15px
        }

        .modal.open {
            display: flex
        }

        .modal-box {
            background: var(--panel);
            border: 1px solid #344761;
            border-radius: 17px;
            width: min(850px, 100%);
            max-height: 90vh;
            overflow: auto;
            position: relative
        }

        .modal-close {
            position: absolute;
            right: 12px;
            top: 12px;
            width: 37px;
            height: 37px;
            border: 1px solid var(--line);
            border-radius: 8px;
            background: #0b1321;
            color: white;
            font-size: 20px;
            z-index: 5
        }

        .detail {
            display: grid;
            grid-template-columns: 270px 1fr;
            gap: 24px;
            padding: 25px
        }

        .detail-image {
            width: 100%;
            height: 350px;
            object-fit: contain;
            background: #172740;
            border-radius: 11px
        }

        .detail h2 {
            font-size: 26px;
            margin: 10px 0
        }

        .detail p {
            font-size: 12px;
            color: #bdc9d9;
            line-height: 1.8
        }

        .detail-list {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 8px;
            margin-top: 16px
        }

        .detail-item {
            background: #172740;
            padding: 10px;
            border-radius: 8px;
            min-width: 0
        }

        .detail-item span {
            display: block;
            color: #8092ac;
            font-size: 9px;
            margin-bottom: 5px
        }

        .detail-item strong {
            font-size: 11px;
            overflow-wrap: anywhere
        }

        .toast {
            position: fixed;
            right: 20px;
            bottom: 20px;
            background: #172740;
            border: 1px solid var(--gold);
            padding: 12px 17px;
            border-radius: 9px;
            display: none;
            z-index: 80;
            font-size: 11px
        }

        footer {
            border-top: 1px solid var(--line);
            margin-top: 45px;
            padding: 22px;
            text-align: center;
            color: #71829b;
            font-size: 10px
        }

        @media(max-width:850px) {
            .layout {
                grid-template-columns: 1fr
            }

            .sidebar {
                position: relative;
                top: 0;
                height: auto;
                display: flex;
                overflow-x: auto;
                padding: 7px;
                border-right: 0;
                border-bottom: 1px solid var(--line)
            }

            .nav-label {
                display: none
            }

            .nav-btn {
                width: auto;
                white-space: nowrap;
                margin: 0 2px;
                padding: 10px
            }

            main {
                padding: 20px 4%
            }
        }

        @media(max-width:600px) {
            .topbar {
                height: 60px;
                padding: 0 3%
            }

            .logo {
                font-size: 17px
            }

            .hero {
                padding: 24px;
                min-height: 290px
            }

            .stats {
                grid-template-columns: repeat(2, 1fr)
            }

            .grid {
                grid-template-columns: repeat(2, minmax(0, 1fr));
                gap: 9px
            }

            .visual {
                height: 175px
            }

            .card-body {
                padding: 10px
            }

            .detail {
                grid-template-columns: 1fr;
                padding: 17px
            }

            .detail-image {
                height: 260px
            }
        }
    </style>
</head>

<body>


    <header class="topbar">
        <div class="logo">GRAND LINE<span>.</span></div>
        <div class="top-actions">
            <button class="btn" onclick="showFavorites()">Избранное ♥</button>
            <button class="btn" onclick="goHome()">Главная</button>
        </div>
    </header>


    <div class="layout">
        <aside class="sidebar">
            <div class="nav-label">ГЛАВНОЕ</div>
            <button class="nav-btn active" data-section="home" onclick="goHome()"><span>⌂</span>Главная</button>
            <div class="nav-label">МИР ONE PIECE</div>
            <button class="nav-btn" data-section="characters"
                onclick="openSection('characters')"><span>♟</span>Персонажи</button>
            <button class="nav-btn" data-section="fruits" onclick="openSection('fruits')"><span>●</span>Дьявольские
                фрукты</button>
            <button class="nav-btn" data-section="affiliations"
                onclick="openSection('affiliations')"><span>⚑</span>Команды и организации</button>
            <button class="nav-btn" data-section="races" onclick="openSection('races')"><span>♧</span>Расы</button>
            <button class="nav-btn" data-section="ships" onclick="openSection('ships')"><span>⚓</span>Корабли</button>
            <button class="nav-btn" data-section="islands"
                onclick="openSection('islands')"><span>⌖</span>Острова</button>
            <button class="nav-btn" data-section="weapons" onclick="openSection('weapons')"><span>✦</span>Оружие и
                предметы</button>
            <div class="nav-label">ИСТОРИЯ</div>
            <button class="nav-btn" data-section="arcs" onclick="openSection('arcs')"><span>◈</span>Арки</button>
            <button class="nav-btn" data-section="episodes" onclick="openSection('episodes')"><span>▶</span>Серии
                аниме</button>
            <button class="nav-btn" data-section="movies" onclick="openSection('movies')"><span>▣</span>Фильмы</button>
            <div class="nav-label">СПРАВОЧНИК</div>
            <button class="nav-btn" data-section="bounties"
                onclick="openSection('bounties')"><span>฿</span>Награды</button>
            <button class="nav-btn" data-section="haki" onclick="openSection('haki')"><span>✧</span>Хаки</button>
        </aside>


        <main>
            <section id="homePage">
                <div class="hero">
                    <div class="hero-content">
                        <div class="eyebrow">ЭНЦИКЛОПЕДИЯ МИРА ONE PIECE</div>
                        <h1>ТВОЁ ПРИКЛЮЧЕНИЕ НАЧИНАЕТСЯ ЗДЕСЬ</h1>
                        <p>Изучай персонажей, команды, дьявольские фрукты, корабли и острова. Узнавай историю каждой
                            арки и находи нужную серию.</p>
                        <button class="gold-btn" onclick="openSection('characters')">Исследовать мир →</button>
                    </div>
                </div>
                <div class="stats">
                    <div class="stat"><strong id="statCharacters">—</strong><span>Персонажей</span></div>
                    <div class="stat"><strong id="statFruits">—</strong><span>Дьявольских фруктов</span></div>
                    <div class="stat"><strong id="statEpisodes">—</strong><span>Серий аниме</span></div>
                    <div class="stat"><strong id="statArcs">—</strong><span>Сюжетных арок</span></div>
                </div>
                <div class="section-head">
                    <div>
                        <h2>Главные герои</h2>
                        <p>Знаменитые персонажи One Piece</p>
                    </div><button class="btn" onclick="openSection('characters')">Все персонажи →</button>
                </div>
                <div class="featured" id="featured">
                    <div class="loading">Загружаем героев...</div>
                </div>
                <div class="section-head">
                    <div>
                        <h2>Исследуй мир</h2>
                        <p>Основные разделы энциклопедии</p>
                    </div>
                </div>
                <div class="grid" id="homeCategories"></div>
            </section>


            <section id="catalogPage" style="display:none">
                <div class="section-head">
                    <div>
                        <div class="eyebrow">GRAND LINE · СПРАВОЧНИК</div>
                        <h2 id="sectionTitle">Персонажи</h2>
                        <p id="sectionSubtitle"></p>
                    </div>
                </div>
                <div class="toolbar">
                    <input class="search" id="searchInput" placeholder="Поиск по названию..." oninput="applyFilters()">
                    <select class="select" id="sortSelect" onchange="applyFilters()">
                        <option value="default">По умолчанию</option>
                        <option value="az">По алфавиту</option>
                        <option value="za">По алфавиту наоборот</option>
                    </select>
                    <select class="select" id="filterSelect" onchange="applyFilters()">
                        <option value="all">Все записи</option>
                    </select>
                </div>
                <div id="catalogGrid" class="grid"></div>
                <div id="pagination" class="pagination"></div>
            </section>
            <footer>GRAND LINE · Фанатская энциклопедия One Piece · Неофициальный проект</footer>
        </main>
    </div>


    <div class="modal" id="detailModal" onclick="if(event.target===this)closeModal()">
        <div class="modal-box"><button class="modal-close" onclick="closeModal()">×</button>
            <div id="detailContent"></div>
        </div>
    </div>
    <div class="toast" id="toast"></div>


    <script>
        'use strict';

        const API = 'https://www.onepieceapi.com/api';
        const sections = {
            characters: { title: 'Персонажи', subtitle: 'Пираты, дозорные, революционеры и другие герои', endpoint: 'characters' },
            fruits: { title: 'Дьявольские фрукты', subtitle: 'Парамеции, зоаны и логии', endpoint: 'devil-fruits' },
            affiliations: { title: 'Команды и организации', subtitle: 'Пиратские команды и организации', endpoint: 'affiliations' },
            races: { title: 'Расы', subtitle: 'Народы и племена мира One Piece', endpoint: 'races' },
            ships: { title: 'Корабли', subtitle: 'Знаменитые корабли и суда', endpoint: 'ships' },
            islands: { title: 'Острова', subtitle: 'Места и территории мира One Piece', endpoint: 'islands' },
            weapons: { title: 'Оружие и предметы', subtitle: 'Предметы мира One Piece', endpoint: 'weapons' },
            arcs: { title: 'Сюжетные арки', subtitle: 'Истории в порядке повествования', endpoint: 'arcs' },
            episodes: { title: 'Серии аниме', subtitle: 'Каталог эпизодов One Piece', endpoint: 'episodes' },
            movies: { title: 'Фильмы', subtitle: 'Полнометражные фильмы One Piece', endpoint: 'movies' },
            bounties: { title: 'Награды', subtitle: 'Розыскные суммы персонажей', endpoint: 'bounties' },
            haki: { title: 'Хаки', subtitle: 'Три основных вида Хаки', endpoint: 'haki' }
        };

        const knownNames = {
            'Monkey D. Luffy': 'Монки Д. Луффи', 'Roronoa Zoro': 'Ророноа Зоро',
            'Nami': 'Нами', 'Usopp': 'Усопп', 'Sanji': 'Санджи',
            'Tony Tony Chopper': 'Тони Тони Чоппер', 'Nico Robin': 'Нико Робин',
            'Franky': 'Фрэнки', 'Brook': 'Брук', 'Jinbe': 'Дзимбэй',
            'Shanks': 'Шанкс', 'Portgas D. Ace': 'Портгас Д. Эйс',
            'Sabo': 'Сабо', 'Trafalgar D. Water Law': 'Трафальгар Д. Ватер Ло',
            'Dracule Mihawk': 'Дракуль Михок', 'Buggy': 'Багги',
            'Marshall D. Teach': 'Маршалл Д. Тич', 'Edward Newgate': 'Эдвард Ньюгейт',
            'Kaido': 'Кайдо', 'Charlotte Linlin': 'Шарлотта Линлин',
            'Going Merry': 'Гоинг Мерри', 'Thousand Sunny': 'Тысяча Санни',
            'Straw Hat Pirates': 'Пираты Соломенной Шляпы',
            'Red Hair Pirates': 'Пираты Красноволосого',
            'Blackbeard Pirates': 'Пираты Чёрной Бороды',
            'Heart Pirates': 'Пираты Сердца',
            'World Government': 'Мировое правительство', 'Marines': 'Морской дозор'
        };

        const featuredNames = [
            'Monkey D. Luffy', 'Roronoa Zoro', 'Nami', 'Sanji',
            'Shanks', 'Trafalgar D. Water Law', 'Portgas D. Ace', 'Nico Robin'
        ];

        let dataCache = {};
        let currentSection = 'home';
        let currentData = [];
        let filteredData = [];
        let currentPage = 1;
        const pageSize = 24;
        let favorites = new Set();
        try { favorites = new Set(JSON.parse(localStorage.getItem('gl_favorites') || '[]')) } catch (e) { favorites = new Set() }
        let externalImageCache = new Map();

        function rawName(value) {
            if (!value) return '';
            if (typeof value === 'string') return value;
            return value.en || value.romaji || value.jp || value.name || '';
        }
        function nameOf(value) {
            const name = rawName(value);
            return knownNames[name] || name || 'Без названия';
        }
        function esc(value) {
            return String(value ?? '').replace(/[&<>"']/g, char => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[char]));
        }
        function idOf(item) { return String(item.id ?? item.number ?? item.slug ?? rawName(item.name)) }
        function imgOf(item) { return item?.image_url || item?.image || item?.thumbnail || '' }
        function statusRu(value) {
            const v = String(value || '').toLowerCase();
            if (v === 'alive') return 'Жив';
            if (v === 'deceased') return 'Погиб';
            if (v === 'unknown') return 'Неизвестно';
            return value || 'Неизвестно';
        }
        function kindRu(value) {
            return ({ Paramecia: 'Парамеция', Zoan: 'Зоан', Logia: 'Логия', canon: 'Канон', filler: 'Филлер' })[value] || value || '';
        }
        function shortDate(value) {
            if (!value) return 'Дата неизвестна';
            const date = new Date(value);
            return Number.isNaN(date.getTime()) ? String(value) : date.toLocaleDateString('ru-RU');
        }
        function description(item, key) {
            if (key === 'characters') return [item.age ? 'Возраст: ' + item.age : '', item.extra_data?.epithet, item.extra_data?.occupation].filter(Boolean).join(' · ') || 'Персонаж мира One Piece';
            if (key === 'fruits') return kindRu(item.type) || 'Дьявольский фрукт';
            if (key === 'affiliations') return 'Участников: ' + (item.memberCount ?? item.members?.length ?? '—');
            if (key === 'races') return item.homeland || 'Народ мира One Piece';
            if (key === 'ships') return [item.type, statusRu(item.status)].filter(Boolean).join(' · ');
            if (key === 'islands') return item.sea ? 'Море: ' + item.sea : 'Остров мира One Piece';
            if (key === 'weapons') return [item.type, item.category, item.grade].filter(Boolean).join(' · ');
            if (key === 'arcs') return [item.saga, kindRu(item.type)].filter(Boolean).join(' · ') || 'Сюжетная арка One Piece';
            if (key === 'episodes') return 'Эпизод №' + (item.number ?? '—') + ' · ' + shortDate(item.air_date);
            if (key === 'movies') return 'Премьера: ' + shortDate(item.release_date);
            if (key === 'bounties') return Number(item.amount || 0).toLocaleString('ru-RU') + ' ฿';
            if (key === 'haki') return item.description || 'Вид Хаки';
            return '';
        }

        async function fetchPage(endpoint, page = 1) {
            const url = new URL(API + '/' + endpoint);
            url.searchParams.set('page', page);
            url.searchParams.set('limit', '100');
            const response = await fetch(url);
            if (!response.ok) throw new Error('Ошибка сервера: ' + response.status);
            const json = await response.json();
            const rows = Array.isArray(json) ? json : (json.data || json.results || json.items || []);
            if (!Array.isArray(rows)) throw new Error('Сервер вернул неизвестный формат данных');
            return { rows, total: Number(json.total || response.headers.get('X-Total-Count') || 0) };
        }

        async function loadAll(key, force = false) {
            if (dataCache[key] && !force) return dataCache[key];
            let all = [];
            for (let page = 1; page <= 40; page++) {
                const result = await fetchPage(sections[key].endpoint, page);
                all.push(...result.rows);
                if (result.rows.length < 100 || (result.total && all.length >= result.total)) break;
            }
            dataCache[key] = all;
            return all;
        }

        async function loadDetail(key, item) {
            const endpoint = sections[key].endpoint;
            const id = key === 'haki' ? (item.slug || item.id) : item.id;
            if (id === undefined || id === null) return item;
            const response = await fetch(API + '/' + endpoint + '/' + encodeURIComponent(id));
            if (!response.ok) throw new Error('Не удалось загрузить подробности');
            const json = await response.json();
            return json.data || json;
        }

        function externalKey(item, key) { return key + ':' + idOf(item) }
        async function findExternalImage(item, key) {
            const cacheKey = externalKey(item, key);
            if (externalImageCache.has(cacheKey)) return externalImageCache.get(cacheKey);
            const title = key === 'episodes' ? 'Episode ' + Number(item.number) : rawName(item.name);
            if (!title) return '';
            const params = new URLSearchParams({
                action: 'query', generator: 'search', gsrsearch: 'intitle:"' + title + '"',
                gsrnamespace: '0', gsrlimit: '8', prop: 'pageimages',
                piprop: 'thumbnail|original', pithumbsize: '900', format: 'json', origin: '*'
            });
            const promise = (async () => {
                try {
                    const response = await fetch('https://onepiece.fandom.com/api.php?' + params);
                    if (!response.ok) return '';
                    const json = await response.json();
                    const pages = Object.values(json.query?.pages || {});
                    const target = pages.find(page => {
                        const actual = String(page.title || '').toLowerCase();
                        if (key === 'episodes') return actual.includes('episode ' + Number(item.number));
                        return actual.includes(title.toLowerCase().replace(/\s+arc$/i, ''));
                    });
                    return target?.original?.source || target?.thumbnail?.source || '';
                } catch (error) { console.warn('Не удалось найти изображение:', error); return '' }
            })();
            externalImageCache.set(cacheKey, promise);
            const result = await promise;
            externalImageCache.set(cacheKey, result);
            return result;
        }

        async function applyExternalImages(items, key) {
            if (!['arcs', 'episodes'].includes(key)) return;
            for (const item of items) {
                const cacheKey = externalKey(item, key);
                const nodes = [...document.querySelectorAll('[data-external-key]')].filter(n => n.dataset.externalKey === cacheKey);
                if (!nodes.length) continue;
                const url = await findExternalImage(item, key);
                nodes.forEach(node => {
                    if (url) {
                        const img = document.createElement('img');
                        img.className = node.dataset.detail ? 'detail-image' : 'main-img';
                        img.src = url; img.alt = nameOf(item.name); img.loading = 'lazy';
                        img.onerror = () => { node.replaceWith(Object.assign(document.createElement('div'), { className: 'no-image', textContent: 'Обложка недоступна' })) };
                        node.replaceWith(img);
                    } else {
                        node.textContent = 'Подходящая обложка не найдена';
                    }
                });
            }
        }

        function imageMarkup(item, key) {
            const url = imgOf(item);
            if (url) return `<img class="main-img" loading="lazy" src="${esc(url)}" alt="${esc(nameOf(item.name))}" onerror="this.remove()">`;
            if (key === 'arcs' || key === 'episodes') return `<div class="no-image" data-external-key="${esc(externalKey(item, key))}">Ищем подходящую обложку...</div>`;
            return '<div class="no-image">Изображение отсутствует в базе данных</div>';
        }

        function cardHTML(item, key) {
            const id = idOf(item);
            const saved = favorites.has(id);
            let tag = '';
            if (key === 'characters') tag = statusRu(item.status);
            if (key === 'episodes') tag = 'СЕРИЯ №' + (item.number ?? '—');
            if (key === 'arcs') tag = kindRu(item.type);
            return `<article class="card" onclick="openDetail('${esc(id)}','${key}')">
  <div class="visual ${['islands', 'ships', 'affiliations'].includes(key) ? 'cover' : ''}" ${imgOf(item) ? `style="--photo:url('${esc(imgOf(item))}')"` : ''}>
   ${imageMarkup(item, key)}
   ${tag ? `<span class="tag">${esc(tag)}</span>` : ''}
   <button class="heart ${saved ? 'saved' : ''}" onclick="event.stopPropagation();toggleFavorite('${esc(id)}','${key}')">${saved ? '♥' : '♡'}</button>
  </div>
  <div class="card-body">
   <h3 class="card-title">${esc(nameOf(item.name) || item.name || 'Без названия')}</h3>
   <div class="card-desc">${esc(description(item, key) || 'Информация из энциклопедии')}</div>
   <div class="card-meta">ПОДРОБНЕЕ →</div>
  </div>
 </article>`;
        }

        function setActive(key) {
            document.querySelectorAll('.nav-btn').forEach(button => button.classList.toggle('active', button.dataset.section === key));
        }
        function goHome() {
            currentSection = 'home';
            document.getElementById('homePage').style.display = 'block';
            document.getElementById('catalogPage').style.display = 'none';
            setActive('home');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }
        function openSection(key) {
            if (!sections[key]) return;
            currentSection = key; currentPage = 1;
            document.getElementById('homePage').style.display = 'none';
            document.getElementById('catalogPage').style.display = 'block';
            document.getElementById('sectionTitle').textContent = sections[key].title;
            document.getElementById('sectionSubtitle').textContent = sections[key].subtitle;
            document.getElementById('searchInput').value = '';
            document.getElementById('filterSelect').innerHTML = '<option value="all">Все записи</option>';
            setActive(key);
            renderSection(key);
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        async function renderSection(key) {
            const grid = document.getElementById('catalogGrid');
            grid.innerHTML = '<div class="loading"><div class="spinner"></div>Загружаем данные...</div>';
            document.getElementById('pagination').innerHTML = '';
            try {
                currentData = await loadAll(key);
                fillFilters(key);
                applyFilters();
            } catch (error) {
                console.error(error);
                grid.innerHTML = `<div class="empty">Не удалось загрузить раздел.<br><br>${esc(error.message)}<br><br>Проверь интернет-соединение и попробуй обновить страницу.</div>`;
            }
        }
        function fillFilters(key) {
            const select = document.getElementById('filterSelect');
            let options = [];
            if (key === 'characters') options = [['alive', 'Живые'], ['deceased', 'Погибшие'], ['unknown', 'Неизвестный статус']];
            if (key === 'fruits') options = [['Paramecia', 'Парамеция'], ['Zoan', 'Зоан'], ['Logia', 'Логия']];
            if (key === 'arcs') options = [['canon', 'Канон'], ['filler', 'Филлер']];
            options.forEach(([value, label]) => {
                const option = document.createElement('option');
                option.value = value; option.textContent = label; select.appendChild(option);
            });
        }
        function applyFilters() {
            const query = document.getElementById('searchInput').value.toLowerCase().trim();
            const filter = document.getElementById('filterSelect').value;
            const sort = document.getElementById('sortSelect').value;
            let rows = currentData.filter(item => {
                const text = (rawName(item.name) + ' ' + nameOf(item.name) + ' ' + JSON.stringify(item)).toLowerCase();
                let match = !query || text.includes(query);
                if (filter !== 'all') {
                    if (currentSection === 'characters') match = match && String(item.status).toLowerCase() === filter;
                    if (currentSection === 'fruits') match = match && String(item.type).toLowerCase() === filter.toLowerCase();
                    if (currentSection === 'arcs') match = match && item.type === filter;
                }
                return match;
            });
            if (sort === 'az') rows.sort((a, b) => nameOf(a.name).localeCompare(nameOf(b.name), 'ru'));
            if (sort === 'za') rows.sort((a, b) => nameOf(b.name).localeCompare(nameOf(a.name), 'ru'));
            filteredData = rows; currentPage = 1; renderCards();
        }
        function renderCards() {
            const grid = document.getElementById('catalogGrid');
            const start = (currentPage - 1) * pageSize;
            const items = filteredData.slice(start, start + pageSize);
            if (!items.length) {
                grid.innerHTML = '<div class="empty">Ничего не найдено. Попробуй изменить запрос.</div>';
                document.getElementById('pagination').innerHTML = '';
                return;
            }
            grid.innerHTML = items.map(item => cardHTML(item, currentSection)).join('');
            renderPagination();
            applyExternalImages(items, currentSection);
        }
        function renderPagination() {
            const pages = Math.ceil(filteredData.length / pageSize);
            const el = document.getElementById('pagination');
            if (pages <= 1) {
                el.innerHTML = `<span style="font-size:10px;color:var(--muted)">${filteredData.length} записей</span>`;
                return;
            }
            let html = `<button class="page-btn" onclick="changePage(${currentPage - 1})" ${currentPage === 1 ? 'disabled' : ''}>←</button>`;
            for (let i = Math.max(1, currentPage - 2); i <= Math.min(pages, currentPage + 2); i++) {
                html += `<button class="page-btn ${i === currentPage ? 'active' : ''}" onclick="changePage(${i})">${i}</button>`;
            }
            html += `<button class="page-btn" onclick="changePage(${currentPage + 1})" ${currentPage === pages ? 'disabled' : ''}>→</button>`;
            html += `<span style="font-size:10px;color:var(--muted)">${filteredData.length} записей</span>`;
            el.innerHTML = html;
        }
        function changePage(page) {
            const pages = Math.ceil(filteredData.length / pageSize);
            if (page < 1 || page > pages) return;
            currentPage = page; renderCards();
            window.scrollTo({ top: 230, behavior: 'smooth' });
        }

        function detailFields(item, key) {
            const fields = [];
            const add = (label, value) => { if (value !== undefined && value !== null && value !== '') fields.push([label, value]) };
            if (key === 'characters') {
                add('Статус', statusRu(item.status)); add('Возраст', item.age ? item.age + ' лет' : '');
                add('Рост', item.height ? item.height + ' см' : ''); add('Род занятий', item.extra_data?.occupation);
                add('Прозвище', item.extra_data?.epithet);
                add('Награды', item.bounties?.map(b => Number(b.amount || 0).toLocaleString('ru-RU') + ' ฿').join(', '));
                add('Фрукты', item.devil_fruits?.map(x => nameOf(x.name)).join(', '));
                add('Команды', item.affiliations?.map(x => nameOf(x.name)).join(', '));
                add('Расы', item.races?.map(x => nameOf(x.name)).join(', '));
            }
            if (key === 'fruits') { add('Тип', kindRu(item.type)); add('Подтип', item.sub_type); add('Модель', nameOf(item.model)) }
            if (key === 'affiliations') { add('Количество участников', item.memberCount ?? item.members?.length); add('Участники', item.members?.map(x => nameOf(x.name)).join(', ')) }
            if (key === 'races') { add('Тип', kindRu(item.kind)); add('Родина', item.homeland); add('Особенности', item.features); add('Количество представителей', item.memberCount) }
            if (key === 'ships') { add('Тип', item.type); add('Статус', statusRu(item.status)) }
            if (key === 'islands') add('Море', item.sea);
            if (key === 'weapons') { add('Категория', kindRu(item.category)); add('Тип', item.type); add('Класс', item.grade) }
            if (key === 'arcs') { add('Сага', item.saga); add('Тип', kindRu(item.type)); add('Порядковый номер', item.number); add('Серии', item.episode_start != null ? item.episode_start + ' — ' + (item.episode_end ?? 'не указано') : '') }
            if (key === 'episodes') { add('Номер серии', item.number); add('Дата выхода', shortDate(item.air_date)); add('Арка', item.arc ? nameOf(item.arc.name) : '') }
            if (key === 'movies') { add('Номер фильма', item.number); add('Дата премьеры', shortDate(item.release_date)) }
            if (key === 'bounties') add('Размер награды', Number(item.amount || 0).toLocaleString('ru-RU') + ' ฿');
            if (key === 'haki') { add('Пользователей', item.userCount); add('Описание', item.description); add('Известные пользователи', item.users?.map(x => nameOf(x.name)).join(', ')) }
            return fields;
        }

        async function openDetail(id, key) {
            const source = (dataCache[key] || []).find(item => idOf(item) === String(id));
            if (!source) return;
            let item = { ...source };
            try {
                if (!['episodes', 'movies', 'bounties'].includes(key)) {
                    const detail = await loadDetail(key, item);
                    item = { ...item, ...detail };
                }
            } catch (error) { console.warn('Подробности не загрузились:', error) }
            const name = nameOf(item.name) || item.name || 'Без названия';
            const image = imgOf(item);
            const fields = detailFields(item, key);
            document.getElementById('detailContent').innerHTML = `
 <div class="detail">
  <div>${image
                    ? `<img class="detail-image" src="${esc(image)}" alt="${esc(name)}" onerror="this.style.display='none'">`
                    : (['arcs', 'episodes'].includes(key)
                        ? `<div class="detail-image no-image" data-detail="1" data-external-key="${esc(externalKey(item, key))}">Ищем обложку...</div>`
                        : `<div class="detail-image no-image">Изображение отсутствует в базе</div>`)}</div>
  <div>
   <div class="eyebrow">${esc(sections[key].title)}</div>
   <h2>${esc(name)}</h2>
   <p>${esc(item.description || description(item, key) || 'Подробная информация об этом элементе мира One Piece.')}</p>
   <div class="detail-list">${fields.map(([label, value]) => `<div class="detail-item"><span>${esc(label)}</span><strong>${esc(value)}</strong></div>`).join('')}</div>
   <button class="gold-btn" style="margin-top:18px" onclick="toggleFavorite('${esc(id)}','${key}')">♡ Добавить в избранное</button>
  </div>
 </div>`;
            document.getElementById('detailModal').classList.add('open');
            if (!image && ['arcs', 'episodes'].includes(key)) applyExternalImages([item], key);
        }
        function closeModal() { document.getElementById('detailModal').classList.remove('open') }

        function toggleFavorite(id, key) {
            id = String(id);
            if (favorites.has(id)) favorites.delete(id); else favorites.add(id);
            try { localStorage.setItem('gl_favorites', JSON.stringify([...favorites])) } catch (error) { }
            toast(favorites.has(id) ? 'Добавлено в избранное' : 'Удалено из избранного');
            if (sections[currentSection]) renderCards();
            if (currentSection === 'favorites') showFavorites();
        }
        function toast(message) {
            const el = document.getElementById('toast');
            el.textContent = message; el.style.display = 'block';
            clearTimeout(window.toastTimer);
            window.toastTimer = setTimeout(() => el.style.display = 'none', 1800);
        }
        function showFavorites() {
            const rows = [];
            Object.entries(dataCache).forEach(([key, items]) => items.forEach(item => {
                if (favorites.has(idOf(item))) rows.push({ item, key });
            }));
            currentSection = 'favorites';
            document.getElementById('homePage').style.display = 'none';
            document.getElementById('catalogPage').style.display = 'block';
            document.getElementById('sectionTitle').textContent = 'Избранное';
            document.getElementById('sectionSubtitle').textContent = 'Сохранённые записи';
            document.getElementById('catalogGrid').innerHTML = rows.length
                ? rows.map(row => cardHTML(row.item, row.key)).join('')
                : '<div class="empty">Здесь пока пусто. Нажми ♡ на карточке, чтобы сохранить запись.</div>';
            document.getElementById('pagination').innerHTML = '';
            document.getElementById('searchInput').value = '';
            document.getElementById('filterSelect').innerHTML = '<option value="all">Все записи</option>';
            setActive('');
        }

        function renderHomeCategories() {
            const categories = [
                ['characters', 'Персонажи', 'Герои и злодеи', '♟'],
                ['fruits', 'Дьявольские фрукты', 'Способности и силы', '●'],
                ['affiliations', 'Команды', 'Пиратские команды и организации', '⚑'],
                ['races', 'Расы', 'Народы мира', '♧'],
                ['ships', 'Корабли', 'Знаменитые суда', '⚓'],
                ['islands', 'Острова', 'Места приключений', '⌖'],
                ['weapons', 'Оружие и предметы', 'Важные предметы мира', '✦'],
                ['arcs', 'Арки', 'Сюжетные истории', '◈'],
                ['episodes', 'Серии', 'Каталог эпизодов', '▶'],
                ['movies', 'Фильмы', 'Полнометражные истории', '▣'],
                ['bounties', 'Награды', 'Розыскные суммы', '฿'],
                ['haki', 'Хаки', 'Виды Хаки', '✧']
            ];
            document.getElementById('homeCategories').innerHTML = categories.map(([key, title, desc, icon]) => `
  <article class="card" onclick="openSection('${key}')">
   <div class="visual"><div class="no-image" style="font-size:34px;color:var(--gold)">${icon}</div></div>
   <div class="card-body"><h3 class="card-title">${title}</h3><div class="card-desc">${desc}</div><div class="card-meta">ОТКРЫТЬ →</div></div>
  </article>`).join('');
        }
        async function renderFeatured() {
            const box = document.getElementById('featured');
            try {
                const characters = dataCache.characters || await loadAll('characters');
                const chosen = featuredNames.map(name => characters.find(item => rawName(item.name) === name)).filter(Boolean);
                box.innerHTML = chosen.map(item => `
   <div class="feature" onclick="openSection('characters');setTimeout(()=>openDetail('${esc(idOf(item))}','characters'),500)">
    <img loading="lazy" src="${esc(imgOf(item))}" alt="${esc(nameOf(item.name))}" onerror="this.style.visibility='hidden'">
    <div>${esc(nameOf(item.name))}</div>
   </div>`).join('');
                if (!chosen.length) box.innerHTML = '<div class="empty">Главные герои появятся после загрузки данных.</div>';
            } catch (error) { box.innerHTML = '<div class="empty">Не удалось загрузить героев.</div>' }
        }
        async function init() {
            renderHomeCategories();
            const tasks = [['characters', 'statCharacters'], ['fruits', 'statFruits'], ['episodes', 'statEpisodes'], ['arcs', 'statArcs']];
            await Promise.all(tasks.map(async ([key, id]) => {
                try {
                    const data = await loadAll(key);
                    document.getElementById(id).textContent = data.length.toLocaleString('ru-RU');
                } catch (error) { document.getElementById(id).textContent = '—' }
            }));
            await renderFeatured();
        }
        document.addEventListener('keydown', event => { if (event.key === 'Escape') closeModal() });
        init();
    </script>


</body>

</html>
