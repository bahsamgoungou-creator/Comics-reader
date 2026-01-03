<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Comics Reader - Bandes Dessinées Gratuites</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
            padding: 30px 0;
        }

        .header h1 {
            font-size: 3rem;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            animation: fadeInDown 1s ease-out;
        }

        .header p {
            font-size: 1.2rem;
            opacity: 0.9;
            animation: fadeInUp 1s ease-out 0.3s both;
        }

        .search-bar {
            max-width: 600px;
            margin: 0 auto 40px;
            position: relative;
            animation: fadeIn 1s ease-out 0.6s both;
        }

        .search-input {
            width: 100%;
            padding: 15px 50px 15px 20px;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            outline: none;
        }

        .search-btn {
            position: absolute;
            right: 5px;
            top: 50%;
            transform: translateY(-50%);
            background: #4299e1;
            border: none;
            border-radius: 50%;
            width: 40px;
            height: 40px;
            color: white;
            cursor: pointer;
            transition: background 0.3s ease;
        }

        .search-btn:hover {
            background: #3182ce;
        }

        .categories {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-bottom: 40px;
            flex-wrap: wrap;
            animation: fadeIn 1s ease-out 0.9s both;
        }

        .category-btn {
            background: rgba(255,255,255,0.2);
            border: 2px solid rgba(255,255,255,0.3);
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
        }

        .category-btn:hover,
        .category-btn.active {
            background: white;
            color: #667eea;
            transform: translateY(-2px);
        }

        .comics-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 30px;
            margin-bottom: 50px;
        }

        .comic-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            cursor: pointer;
            animation: fadeInUp 0.6s ease-out;
        }

        .comic-card:hover {
            transform: translateY(-10px) scale(1.02);
            box-shadow: 0 25px 50px rgba(0,0,0,0.15);
        }

        .comic-cover {
            width: 100%;
            height: 350px;
            background: linear-gradient(45deg, #f093fb 0%, #f5576c 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: white;
            position: relative;
            overflow: hidden;
        }

        .comic-cover::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><circle cx="20" cy="20" r="2" fill="rgba(255,255,255,0.1)"/><circle cx="80" cy="40" r="3" fill="rgba(255,255,255,0.1)"/><circle cx="40" cy="80" r="1" fill="rgba(255,255,255,0.1)"/></svg>');
        }

        .comic-info {
            padding: 25px;
        }

        .comic-title {
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 10px;
            color: #2d3748;
        }

        .comic-author {
            color: #718096;
            font-size: 0.95rem;
            margin-bottom: 15px;
        }

        .comic-description {
            color: #4a5568;
            line-height: 1.6;
            margin-bottom: 20px;
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .comic-stats {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-top: 15px;
            border-top: 1px solid #e2e8f0;
        }

        .comic-pages {
            display: flex;
            align-items: center;
            color: #718096;
            font-size: 0.9rem;
        }

        .comic-pages i {
            margin-right: 5px;
        }

        .read-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.9rem;
            transition: all 0.3s ease;
        }

        .read-btn:hover {
            transform: translateY(-1px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.9);
            backdrop-filter: blur(5px);
        }

        .modal-content {
            position: relative;
            margin: 2% auto;
            width: 95%;
            max-width: 1200px;
            height: 90vh;
            background: #1a202c;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 25px 50px rgba(0,0,0,0.5);
        }

        .reader-header {
            background: #2d3748;
            color: white;
            padding: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .reader-title {
            font-size: 1.5rem;
            font-weight: 600;
        }

        .reader-controls {
            display: flex;
            gap: 15px;
            align-items: center;
        }

        .control-btn {
            background: rgba(255,255,255,0.1);
            border: none;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
        }

        .control-btn:hover {
            background: rgba(255,255,255,0.2);
            transform: scale(1.1);
        }

        .reader-container {
            height: calc(100% - 80px);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            position: relative;
        }

        .comic-page {
            max-width: 100%;
            max-height: 100%;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            background: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            color: #4a5568;
            text-align: center;
            padding: 40px;
        }

        .page-nav {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            background: rgba(0,0,0,0.5);
            color: white;
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 1.2rem;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
        }

        .page-nav:hover {
            background: rgba(0,0,0,0.7);
            transform: translateY(-50%) scale(1.1);
        }

        .page-nav.prev {
            left: 20px;
        }

        .page-nav.next {
            right: 20px;
        }

        .page-info {
            position: absolute;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0,0,0,0.7);
            color: white;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 0.9rem;
            backdrop-filter: blur(10px);
        }

        .close {
            color: white;
            font-size: 28px;
            font-weight: bold;
            cursor: pointer;
            transition: color 0.3s ease;
        }

        .close:hover {
            color: #cbd5e0;
        }

        .loading {
            display: inline-block;
            width: 40px;
            height: 40px;
            border: 4px solid rgba(255,255,255,0.3);
            border-radius: 50%;
            border-top-color: white;
            animation: spin 1s ease-in-out infinite;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes fadeInDown {
            from { opacity: 0; transform: translateY(-30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }
            
            .comics-grid {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
                gap: 20px;
            }
            
            .modal-content {
                width: 100%;
                height: 100vh;
                margin: 0;
                border-radius: 0;
            }
            
            .reader-header {
                padding: 15px;
            }
            
            .page-nav {
                width: 40px;
                height: 40px;
                font-size: 1rem;
            }
        }

        .no-results {
            text-align: center;
            color: white;
            font-size: 1.2rem;
            margin: 50px 0;
            animation: fadeIn 0.5s ease-out;
        }

        .no-results i {
            font-size: 3rem;
            margin-bottom: 20px;
            opacity: 0.7;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book-open"></i> Comics Reader</h1>
            <p>Découvrez et lisez des bandes dessinées gratuites en ligne</p>
        </div>

        <div class="search-bar">
            <input type="text" class="search-input" placeholder="Rechercher une BD, un auteur..." id="searchInput">
            <button class="search-btn" onclick="searchComics()">
                <i class="fas fa-search"></i>
            </button>
        </div>

        <div class="categories">
            <button class="category-btn active" onclick="filterCategory('all')">Toutes</button>
            <button class="category-btn" onclick="filterCategory('aventure')">Aventure</button>
            <button class="category-btn" onclick="filterCategory('humour')">Humour</button>
            <button class="category-btn" onclick="filterCategory('science-fiction')">Science-Fiction</button>
            <button class="category-btn" onclick="filterCategory('fantastique')">Fantastique</button>
            <button class="category-btn" onclick="filterCategory('historique')">Historique</button>
        </div>

        <div class="comics-grid" id="comicsGrid">
            <!-- Les bandes dessinées seront chargées ici -->
        </div>

        <div id="noResults" class="no-results" style="display: none;">
            <i class="fas fa-search"></i>
            <p>Aucune bande dessinée trouvée</p>
        </div>
    </div>

    <!-- Modal pour lire les BD -->
    <div id="readerModal" class="modal">
        <div class="modal-content">
            <div class="reader-header">
                <div class="reader-title" id="readerTitle"></div>
                <div class="reader-controls">
                    <button class="control-btn" onclick="toggleFullscreen()" title="Plein écran">
                        <i class="fas fa-expand"></i>
                    </button>
                    <button class="control-btn" onclick="closeReader()" title="Fermer">
                        <span class="close">&times;</span>
                    </button>
                </div>
            </div>
            <div class="reader-container">
                <button class="page-nav prev" onclick="previousPage()">
                    <i class="fas fa-chevron-left"></i>
                </button>
                <div class="comic-page" id="comicPage">
                    <div class="loading"></div>
                </div>
                <button class="page-nav next" onclick="nextPage()">
                    <i class="fas fa-chevron-right"></i>
                </button>
                <div class="page-info" id="pageInfo"></div>
            </div>
        </div>
    </div>

    <script>
        // Base de données des bandes dessinées
        const comicsData = [
            {
                id: 1,
                title: "Les Aventures de Space Fox",
                author: "Jean Dupont",
                category: "science-fiction",
                description: "Suivez Space Fox dans ses aventures intergalactiques à travers l'univers. Une BD pleine d'action et d'humour.",
                pages: 45,
                icon: "fas fa-rocket",
                color: "linear-gradient(135deg, #667eea 0%, #764ba2 100%)",
                content: [
                    "Page 1 - Space Fox prépare son vaisseau pour une nouvelle mission",
                    "Page 2 - Décollage vers la planète Xyloph-9",
                    "Page 3 - Rencontre avec les aliens pacifiques",
                    "Page 4 - Un mystérieux signal est détecté",
                    "Page 5 - Space Fox investigate l'anomalie",
                    "Page 6 - Découverte d'une ancienne civilisation",
                    "Page 7 - Les robots attaquent !",
                    "Page 8 - Combat spatial intense",
                    "Page 9 - Space Fox utilise ses pouvoirs",
                    "Page 10 - Victoire contre les robots"
                ]
            },
            {
                id: 2,
                title: "Le Mage Rigolo",
                author: "Marie Martin",
                category: "humour",
                description: "Un mage maladroit qui transforme tout ce qu'il touche en objets ridicules. Des blagues à chaque page !",
                pages: 32,
                icon: "fas fa-hat-wizard",
                color: "linear-gradient(135deg, #f093fb 0%, #f5576c 100%)",
                content: [
                    "Page 1 - Le Mage Rigolo se réveille",
                    "Page 2 - Il transforme son chat en poulet",
                    "Page 3 - Le château devient un gâteau",
                    "Page 4 - Les chevaliers rient aux éclats",
                    "Page 5 - Une potion qui fait péter",
                    "Page 6 - Le dragon qui fait pipi partout",
                    "Page 7 - Le roi devient un cochon",
                    "Page 8 - Tout le monde danse la java"
                ]
            },
            {
                id: 3,
                title: "Les Chevaliers d'Émeraude",
                author: "Pierre Dubois",
                category: "aventure",
                description: "Au Moyen Âge, des chevaliers protègent un trésor magique. Action, courage et honneur garantis !",
                pages: 56,
                icon: "fas fa-shield-alt",
                color: "linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)",
                content: [
                    "Page 1 - Le royaume d'Émeraude est menacé",
                    "Page 2 - Les chevaliers jurent de protéger le trésor",
                    "Page 3 - Le dragon noir approche",
                    "Page 4 - Combat épique dans la forêt",
                    "Page 5 - Le magicien noir lance un sort",
                    "Page 6 - Les chevaliers résistent vaillamment",
                    "Page 7 - L'épée magique est découverte",
                    "Page 8 - Victoire finale contre le mal"
                ]
            },
            {
                id: 4,
                title: "Cyber Punk 2084",
                author: "Alex Tech",
                category: "science-fiction",
                description: "Dans un futur dystopique, un hacker combat le système. Graphismes somptueux et intrigue captivante.",
                pages: 48,
                icon: "fas fa-robot",
                color: "linear-gradient(135deg, #fa709a 0%, #fee140 100%)",
                content: [
                    "Page 1 - Neo Tokyo en 2084",
                    "Page 2 - Le hacker s'éveille",
                    "Page 3 - La corporation contrôle tout",
                    "Page 4 - Révolution dans le cyberespace",
                    "Page 5 - Les androïdes se rebellent",
                    "Page 6 - Combat final dans la matrice",
                    "Page 7 - La liberté est restaurée"
                ]
            },
            {
                id: 5,
                title: "Les Blagues de Toto",
                author: "Sophie Rire",
                category: "humour",
                description: "Les célèbres blagues de Toto en version BD ! Un festival de gags garantis pour rire aux éclats.",
                pages: 24,
                icon: "fas fa-laugh",
                color: "linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%)",
                content: [
                    "Page 1 - Toto à l'école",
                    "Page 2 - La blague du tableau",
                    "Page 3 - Toto et la maîtresse",
                    "Page 4 - Le pipi ridicule",
                    "Page 5 - Toto fait rire toute la classe",
                    "Page 6 - Même le directeur rigole"
                ]
            },
            {
                id: 6,
                title: "Chronos : Le Voyage dans le Temps",
                author: "Dr. When",
                category: "science-fiction",
                description: "Un scientifique voyage à travers les époques. Rencontres historiques et paradoxes temporels.",
                pages: 52,
                icon: "fas fa-clock",
                color: "linear-gradient(135deg, #a8edea 0%, #fed6e3 100%)",
                content: [
                    "Page 1 - La machine à voyager dans le temps",
                    "Page 2 - Rencontre avec les dinosaures",
                    "Page 3 - Le Moyen Âge en direct",
                    "Page 4 - Rencontre avec Léonard de Vinci",
                    "Page 5 - Le futur lointain",
                    "Page 6 - Retour au présent"
                ]
            },
            {
                id: 7,
                title: "Napoléon : L'Aigle de Guerre",
                author: "Victor Histoire",
                category: "historique",
                description: "La vie de Napoléon Bonaparte en BD. Des campagnes militaires à l'Empire, une épopée française.",
                pages: 64,
                icon: "fas fa-crown",
                color: "linear-gradient(135deg, #d299c2 0%, #fef9d7 100%)",
                content: [
                    "Page 1 - Jeune Napoléon à Ajaccio",
                    "Page 2 - Les premières victoires militaires",
                    "Page 3 - Consul de la République",
                    "Page 4 - Sacre empereur",
                    "Page 5 - Campagne de Russie",
                    "Page 6 - Waterloo et abdication"
                ]
            },
            {
                id: 8,
                title: "Les Schtroumpfs",
                author: "Peyo Legacy",
                category: "aventure",
                description: "Les petits personnages bleus dans leurs aventures. Amitié, humour et leçons de vie.",
                pages: 36,
                icon: "fas fa-smile",
                color: "linear-gradient(135deg, #89f7fe 0%, #66a6ff 100%)",
                content: [
                    "Page 1 - Le village des Schtroumpfs",
                    "Page 2 - Le Schtroumpf farceur",
                    "Page 3 - Gargamel attaque",
                    "Page 4 - Les Schtroumpfs s'unissent",
                    "Page 5 - Victoire contre le méchant",
                    "Page 6 - Fête au village"
                ]
            },
            {
                id: 9,
                title: "Lucky Luke : Le Cowboy Solitaire",
                author: "Morris Art",
                category: "aventure",
                description: "Le cowboy qui tire plus vite que son ombre. Western, chevaux et duels légendaires.",
                pages: 44,
                icon: "fas fa-hat-cowboy",
                color: "linear-gradient(135deg, #f6d365 0%, #fda085 100%)",
                content: [
                    "Page 1 - Lucky Luke sur sa route",
                    "Page 2 - Rencontre avec les Dalton",
                    "Page 3 - Le duel au corral",
                    "Page 4 - Rantanplan sauve la situation",
                    "Page 5 - Les bandits sont arrêtés",
                    "Page 6 - Lucky Luke repart seul"
                ]
            },
            {
                id: 10,
                title: "Astérix : Le Gaulois",
                author: "Goscinny Uderzo",
                category: "humour",
                description: "Les aventures d'Astérix et Obélix. Humour, potion magique et romains ridicules.",
                pages: 40,
                icon: "fas fa-cocktail",
                color: "linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%)",
                content: [
                    "Page 1 - Le village gaulois résiste",
                    "Page 2 - Astérix et Obélix partent",
                    "Page 3 - Rencontre avec les romains",
                    "Page 4 - La potion magique",
                    "Page 5 - Les romains sont battus",
                    "Page 6 - Retour au village"
                ]
            }
        ];

        let currentComic = null;
        let currentPage = 0;
        let filteredComics = [...comicsData];

        // Initialisation
        document.addEventListener('DOMContentLoaded', function() {
            renderComics();
            setupEventListeners();
        });

        // Afficher les bandes dessinées
        function renderComics() {
            const grid = document.getElementById('comicsGrid');
            const noResults = document.getElementById('noResults');
            
            grid.innerHTML = '';
            
            if (filteredComics.length === 0) {
                grid.style.display = 'none';
                noResults.style.display = 'block';
                return;
            }
            
            grid.style.display = 'grid';
            noResults.style.display = 'none';

            filteredComics.forEach((comic, index) => {
                const card = document.createElement('div');
                card.className = 'comic-card';
                card.style.animationDelay = `${index * 0.1}s`;
                
                card.innerHTML = `
                    <div class="comic-cover" style="background: ${comic.color}">
                        <i class="${comic.icon}" style="font-size: 4rem; position: relative; z-index: 1;"></i>
                    </div>
                    <div class="comic-info">
                        <div class="comic-title">${comic.title}</div>
                        <div class="comic-author">Par ${comic.author}</div>
                        <div class="comic-description">${comic.description}</div>
                        <div class="comic-stats">
                            <div class="comic-pages">
                                <i class="fas fa-file-alt"></i>
                                ${comic.pages} pages
                            </div>
                            <button class="read-btn" onclick="openReader(${comic.id})">
                                <i class="fas fa-book-reader"></i> Lire
                            </button>
                        </div>
                    </div>
                `;
                
                grid.appendChild(card);
            });
        }

        // Configuration des événements
        function setupEventListeners() {
            // Recherche en temps réel
            document.getElementById('searchInput').addEventListener('input', function() {
                searchComics();
            });

            // Navigation au clavier dans le lecteur
            document.addEventListener('keydown', function(e) {
                if (document.getElementById('readerModal').style.display === 'block') {
                    if (e.key === 'ArrowLeft') previousPage();
                    if (e.key === 'ArrowRight') nextPage();
                    if (e.key === 'Escape') closeReader();
                }
            });
        }

        // Filtrer par catégorie
        function filterCategory(category) {
            // Mettre à jour les boutons actifs
            document.querySelectorAll('.category-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            event.target.classList.add('active');

            // Filtrer les BD
            if (category === 'all') {
                filteredComics = [...comicsData];
            } else {
                filteredComics = comicsData.filter(comic => comic.category === category);
            }
            
            renderComics();
        }

        // Rechercher des BD
        function searchComics() {
            const searchTerm = document.getElementById('searchInput').value.toLowerCase();
            
            if (searchTerm === '') {
                filteredComics = [...comicsData];
            } else {
                filteredComics = comicsData.filter(comic => 
                    comic.title.toLowerCase().includes(searchTerm) ||
                    comic.author.toLowerCase().includes(searchTerm) ||
                    comic.description.toLowerCase().includes(searchTerm)
                );
            }
            
            renderComics();
        }

        // Ouvrir le lecteur
        function openReader(comicId) {
            currentComic = comicsData.find(comic => comic.id === comicId);
            currentPage = 0;
            
            document.getElementById('readerTitle').textContent = currentComic.title;
            document.getElementById('readerModal').style.display = 'block';
            
            showPage();
        }

        // Fermer le lecteur
        function closeReader() {
            document.getElementById('readerModal').style.display = 'none';
            currentComic = null;
            currentPage = 0;
        }

        // Afficher la page actuelle
        function showPage() {
            const pageElement = document.getElementById('comicPage');
            const pageInfo = document.getElementById('pageInfo');
            
            if (currentComic && currentComic.content[currentPage]) {
                pageElement.innerHTML = `
                    <div style="max-width: 800px;">
                        <div style="font-size: 1.5rem; margin-bottom: 20px; color: #2d3748;">
                            ${currentComic.title}
                        </div>
                        <div style="font-size: 1.1rem; line-height: 1.8; color: #4a5568;">
                            ${currentComic.content[currentPage]}
                        </div>
                        <div style="margin-top: 30px; padding: 20px; background: #f7fafc; border-radius: 10px; border-left: 4px solid #4299e1;">
                            <strong style="color: #2b6cb0;">💡 Illustration suggérée :</strong>
                            <p style="margin-top: 10px; color: #4a5568;">
                                Cette page contiendrait normalement des dessins et des bulles de dialogue 
                                pour raconter l'histoire de manière visuelle.
                            </p>
                        </div>
                    </div>
                `;
                
                pageInfo.textContent = `Page ${currentPage + 1} / ${currentComic.content.length}`;
            }
            
            updatePageNavigation();
        }

        // Mettre à jour la navigation des pages
        function updatePageNavigation() {
            const prevBtn = document.querySelector('.page-nav.prev');
            const nextBtn = document.querySelector('.page-nav.next');
            
            prevBtn.style.display = currentPage === 0 ? 'none' : 'block';
            nextBtn.style.display = currentPage === currentComic.content.length - 1 ? 'none' : 'block';
        }

        // Page précédente
        function previousPage() {
            if (currentPage > 0) {
                currentPage--;
                showPage();
            }
        }

        // Page suivante
        function nextPage() {
            if (currentComic && currentPage < currentComic.content.length - 1) {
                currentPage++;
                showPage();
            }
        }

        // Mode plein écran
        function toggleFullscreen() {
            const modal = document.querySelector('.modal-content');
            
            if (!document.fullscreenElement) {
                modal.requestFullscreen().catch(err => {
                    console.log(`Erreur fullscreen: ${err.message}`);
                });
            } else {
                document.exitFullscreen();
            }
        }

        // Fermer le modal en cliquant à l'extérieur
        document.getElementById('readerModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeReader();
            }
        });
    </script>
</body>
</html>
