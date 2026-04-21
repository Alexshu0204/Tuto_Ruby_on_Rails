# Ma doc Ruby on Rails

_Tuto rédiger à partir de la chaine de [Malachi Rails](https://www.youtube.com/@MalachiRails) - [Learn Ruby on Rails 8 Fast – Create a Real Web App in 1 Hour](https://www.youtube.com/watch?v=XNDOqznkZ4Y&t=3023s)._

Note : j'utilise Windows, donc les commandes peuvent différer légèrement si vous utilisez un autre système d'exploitation.

# Table des matières

- [1) Qu'est-ce que Ruby on Rails ?](#1-Qu-est-ce-que-Ruby-on-Rails-)
- [2) Les installations](#2-Les-installations)
- [3) Création d'une nouvelle application Rails](#3-Création-d-une-nouvelle-application-Rails)
- [4) Structure d'une application Rails](#4-Structure-d-une-application-Rails)
- [5) Gem friendly_id](#5-Gem-friendly_id)
- [6) Création des pages](#6-Création-des-pages)

## 1) Qu'est-ce que Ruby on Rails ?

**Ruby on Rails**, souvent abrégé en Rails, est un framework de développement web écrit en **Ruby**. Il a été créé par David Heinemeier Hansson en 2004 et est devenu l'un des frameworks les plus populaires pour le développement d'applications web.

La raison auquelle j'utiliise Rails est que c'est un framework qui permet de **développer rapidement** des applications web grâce à sa **convention plutôt que la configuration**. Il suit le principe de **"Don't Repeat Yourself" (DRY)**, ce qui signifie que les développeurs peuvent éviter de répéter du code et se concentrer sur la logique métier de l'application.

Hélas, la popularité de Rails a diminué ces dernières années, principalement en raison de la montée en puissance de frameworks JavaScript côté client comme React, Angular et Vue.js. Cependant, cette baisse de popularité me donne envie de découvrir ce framework qui a été très influent dans le développement web. J'adore également le langage Ruby, qui est connu pour sa **simplicité et sa lisibilité**, ce qui rend le développement avec Rails agréable.

## 2) Les installations

Pour installer Ruby on Rails, vous devez d'abord installer Ruby. Je recommande d'aller sur le site officiel de Ruby (https://www.ruby-lang.org/en/downloads/) et de suivre les instructions pour votre système d'exploitation. Vous pouvez vérifier que Ruby est correctement installé en ouvrant votre terminal et en tapant la commande suivante :

```bash
ruby -v
```

Une fois que Ruby est installé, vous pouvez installer Rails en utilisant la commande suivante dans votre terminal :

```bash
gem install rails
```
Après l'installation de Rails, vous pouvez vérifier que tout est correctement installé en tapant la commande suivante :

```bash
rails -v
```
Si tout est correctement installé, vous devriez voir la version de Rails que vous avez installée s'afficher dans votre terminal. Vous êtes maintenant prêt à commencer à développer des applications web avec Ruby on Rails !

Là où les choses deviennent intéressantes, c'est lorsque vous commencez à travailler sur des projets Rails. Par défaut, les *gems*(bibliothèques) que vous utilisez dans votre projet sont installées globalement sur votre système. Cependant, il est souvent préférable d'installer les gems localement dans votre projet pour éviter les conflits de versions entre différents projets. Pour ce faire, vous pouvez utiliser la commande suivante dans votre terminal à la racine de votre projet :

```bash
bundle config set --local path 'vendor/bundle'
bundle install
```

### Installer Tailwind CSS avec une gem Ruby

Ensuite, nous allons installer Tailwind CSS pour créer l'interface de notre application, en utilisant la gem `tailwindcss-rails`.

1. Ajoutez la gem dans votre `Gemfile` :

```ruby
gem "tailwindcss-rails"
```

2. Installez les dépendances :

```bash
bundle install
```

3. Lancez l'installation Tailwind pour Rails :

```bash
bin/rails tailwindcss:install
```

Cette commande crée la configuration nécessaire pour Tailwind (notamment le fichier CSS d'entrée) et prépare le pipeline d'assets de Rails.

4. Démarrez l'application :

```bash
bin/dev
```

Si vous n'utilisez pas `bin/dev`, vous pouvez lancer Rails et le watcher Tailwind dans deux terminaux séparés :

```bash
rails server
bin/rails tailwindcss:watch
```

## 3) Création d'une nouvelle application Rails
Pour créer une nouvelle application Rails, vous pouvez utiliser la commande suivante dans votre terminal :

```bash
rails new nom_de_votre_application
```
Dans le tuto de Malachi Rails, il utilise la commande suivante pour créer une nouvelle application Rails avec PostgreSQL comme base de données et Tailwind CSS pour le style (de mon côté, je préfère personnaliser le style moi-même et le nom de mon application est "SiteDeTutos") :

```bash
rails new SiteDeTutos -d postgresql css=tailwind
```
On commence déjà à voir l'une des puissances de Rails qui est le **scaffolding**, c'est-à-dire la **génération automatique de code** pour les différentes parties de l'application. En utilisant cette commande, Rails va créer une **structure de fichiers et de dossiers** pour votre application, ainsi que les fichiers de configuration nécessaires pour utiliser PostgreSQL et Tailwind CSS.

```bash
rails g scaffold Post title:string description:text thumbnail_url:string video_url:string pro:boolean
```
Pour faire une migration de la base de données, vous pouvez utiliser la commande suivante dans votre terminal :

```bash
rails db:migrate
```
Cette commande va appliquer les changements que vous avez définis dans vos fichiers de migration à votre base de données. Les migrations sont utilisées pour créer et modifier les tables de la base de données, ainsi que pour ajouter des colonnes et des index.

Pour démarrer le serveur de développement Rails, vous pouvez utiliser la commande suivante dans votre terminal :

```bash
rails server
```
Attention, si vous utilisez **PostgreSQL** comme dans l'exemple de Malachi Rails, vous devez vérifier dans le fichier **`config/database.yml`** que les **informations de connexion à votre base de données sont correctes (nom de la base de données, nom d'utilisateur, mot de passe, etc.)**. Si vous avez des problèmes pour démarrer le serveur, assurez-vous que PostgreSQL est correctement installé et configuré sur votre système.

```yaml
development:
  <<: *default
  database: site_de_tutos_development
  username: postgres
  password: votre_mot_de_passe
  host: localhost
  port: 5432
```

Remarque, dans votre `database.yml`, Rails vous avait déjà donné la config… mais elle était commentée (donc inactive).

Rails met tout en commentaire pour :
- éviter de casser ton setup par défaut
- te laisser choisir (SQLite / PostgreSQL / etc.)
- rendre le projet portable

Si le serveur ne parvient pas à se connecter à la base de données dû à une mauvaise configuration, une solution que je fais est d'utiliser Docker pour exécuter PostgreSQL dans un conteneur. Cela permet de s'assurer que la base de données est correctement configurée et isolée de votre système local. Vous pouvez utiliser la commande suivante pour démarrer un conteneur PostgreSQL avec Docker :

```bash
docker run --name postgres-rails -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=votre_mot_de_passe -e POSTGRES_DB=site_de_tutos_development -p 5433:5432 -d postgres:16
```
Se rendre ensuite dans le fichier `config/database.yml` et modifier le port de connexion à PostgreSQL pour correspondre au port que vous avez exposé dans Docker (dans cet exemple, j'ai exposé le port 5433) :

```yaml
development:
  <<: *default
  database: site_de_tutos_development
  username: postgres
  password: votre_mot_de_passe
  host: localhost
  port: 5433
```

Une fois que vous avez démarré le serveur de développement Rails, vous pouvez accéder à votre application en ouvrant votre navigateur et en naviguant vers `http://localhost:3000`. Vous devriez voir la page d'accueil de votre application Rails, et vous pouvez commencer à développer votre application web en utilisant les fonctionnalités de Rails.

## 4) Structure d'une application Rails

Voici une structure de base d'une application Rails :

```
my_rails_app/
├── app/
│   ├── controllers/
│   ├── models/
│   ├── views/
│   ├── assets/
├── config/
├── db/
├── Gemfile
├── Rakefile
├── README.md
```
Rails s'appuie sur le modèle MVC (Model-View-Controller) pour organiser le code de l'application. Voici une brève description de chaque dossier et fichier dans la structure d'une application Rails :

- `app/` : contient le code de votre application, y compris les contrôleurs, les modèles, les vues et les actifs (CSS, JavaScript, images).

- `config/` : contient les fichiers de configuration pour votre application, y compris les routes, les paramètres de la base de données et les initialisateurs.

- `db/` : contient les fichiers de migration pour la base de données et les seeds (données d'initialisation).

- `Gemfile` : liste les gems (bibliothèques) que votre application utilise.

- `Rakefile` : contient les tâches Rake personnalisées pour votre application.

- `README.md` : un fichier de documentation pour votre application.

Rails n'est pas seulement un framework orienté vers le back-end, il inclut également des outils pour gérer le front-end, comme les assets (CSS, JavaScript) et les vues. Cela permet aux développeurs de créer des applications web complètes en utilisant un seul framework.

## 5) Gem friendly_id

Lancer le serveur de développement Rails avec la commande suivante dans votre terminal :

```bash
rails server
```
Allez sur la page posts en naviguant vers `http://localhost:3000/posts`. Vous devriez voir une page avec une liste de posts (qui est vide pour l'instant) et des liens pour créer un nouveau post.

Remarque : l'url que l'on voit, par exemple `/posts/1` n'est pas très parlante pour les utilisateurs. C'est pourquoi on peut utiliser on va installer la gem `friendly_id` pour générer des URLs plus conviviales basées sur le titre du post plutôt que sur son ID numérique. Pour ce faire, ajoutez la gem `friendly_id` à votre Gemfile via ce lien : https://rubygems.org/gems/friendly_id

C'est également une bonne pratique de faire du **SEO (Search Engine Optimization)** pour améliorer la visibilité de votre application sur les moteurs de recherche. En utilisant des URLs conviviales, vous pouvez aider les moteurs de recherche à comprendre le contenu de votre application et à l'indexer correctement.

D'ailleurs, c'est quoi une gem ? En Ruby, une gem est une bibliothèque de code qui peut être facilement partagée et réutilisée dans différents projets. Les gems sont utilisées pour ajouter des fonctionnalités à votre application sans avoir à écrire tout le code vous-même. Par exemple, la gem `friendly_id` que nous avons installée permet de générer des URLs conviviales pour nos posts sans que nous ayons à écrire tout le code nécessaire pour le faire.

Après avoir ajouté la gem `friendly_id` à votre Gemfile, vous devez exécuter la commande suivante dans votre terminal pour installer la gem et ses dépendances :

```bash
bundle install
```
Ensuite, vous devez générer une migration pour ajouter une colonne `slug` à votre table `posts` afin de stocker les slugs générés par `friendly_id`. Vous pouvez le faire en utilisant la commande suivante dans votre terminal :

```bash
rails g migration AddSlugToPosts slug:uniq
```
(Note : `slug:uniq` indique que la colonne `slug` doit être unique dans la table `posts`. Slug est un terme utilisé pour désigner une version simplifiée et lisible d'une chaîne de caractères, souvent utilisée dans les URLs pour identifier une ressource de manière conviviale.)

Et pour générer les fichiers nécessaires pour utiliser `friendly_id`, vous pouvez utiliser la commande suivante dans votre terminal :

```bash
rails generate friendly_id
```

Et enfin pour appliquer les migrations à votre base de données, vous pouvez utiliser la commande suivante dans votre terminal :

```bash 
rails db:migrate
```
Par la suite, vous devez configurer votre modèle `Post` pour utiliser `friendly_id`. Ouvrez le fichier `app/models/post.rb` et ajoutez le code suivant :

```ruby
class Post < ApplicationRecord
  extend FriendlyId
  friendly_id :title, use: :slugged
end
```
Une fois fait, allez sur `app/controllers/posts_controller.rb` et modifiez la méthode `set_post` pour trouver les posts en utilisant le slug au lieu de l'ID numérique. Remplacez le code existant par le code suivant :

```ruby
    def set_post
      @post = Post.friendly.find(params[:id]) # Ajoutez .friendly
    end
```
Maintenant relancer le serveur, créez un nouveau post et vous devriez voir que l'URL du post est maintenant basée sur le titre du post plutôt que sur son ID numérique. Par exemple, si vous créez un post avec le titre "Mon premier post", l'URL du post sera quelque chose comme `http://localhost:3000/posts/mon-premier-post` au lieu de `http://localhost:3000/posts/1`.

## 6) Création des pages

Dans ce chapitre, nous allons créer des pages pour notre application Rails. Nous allons créer une page d'accueil, une page de paiement et une page de politique de confidentialité. Pour ce faire, nous allons utiliser la commande suivante dans notre terminal pour générer un contrôleur appelé `Pages` avec les actions `home`, `pricing` et `privacy` :

```bash
rails g controller Pages home pricing privacy
```
Dans le fichier `app/views/pages/home.html.erb`, on remarque que vous pouvez utiliser du code HTML pour créer le contenu de votre page d'accueil. Pour ajouter de la logique à votre page, vous pouvez utiliser du code Ruby intégré dans votre fichier de vue.

La syntaxe est `<% %>`. Pour intégrer du code Ruby, il faut tout simplement mettre à l'intérieur de ces balises. 

```html
<h1>Pages#home</h1>
<p>Find me in app/views/pages/home.html.erb</p>

<%# Nous affichons la liste des posts %>
<%= render partial: "posts/posts_list", locals: { posts: @posts } %>
```
La dernière ligne, là on a 3 idées importantes :

1. `render partial: "posts/posts_list"` : cela indique à Rails de rendre un partial (une vue partielle) situé dans le dossier `app/views/posts` et nommé `_posts_list.html.erb`. 

2. `locals: { posts: @posts }` : cela permet de passer des variables locales à la vue partielle. Dans ce cas, nous passons la variable `@posts` (qui contient la liste des posts) à la vue partielle sous le nom de `posts`.

3. `<%= %>` : cela indique à Rails d'évaluer le code Ruby à l'intérieur des balises et d'afficher le résultat dans la page HTML. Dans ce cas, nous affichons le résultat du rendu de la vue partielle.

Maintenant, nous avons besoin de créer la vue partielle `_posts_list.html.erb` dans le dossier `app/views/posts`. Cette vue partielle va afficher la liste des posts que nous avons passés en tant que variable locale. 
On va commencer par vérifier que la variable `posts` contient bien des posts avant de les afficher. Si la variable `posts` est vide, nous pouvons afficher un message indiquant qu'il n'y a pas de posts à afficher.

```html
<!-- Ce partial affiche la liste des posts -->
<%# Nous récupérons les posts passés en local ou utilisons @posts par défaut %>
<% posts = local_assigns.fetch(:posts, @posts) %> 
<% if posts.any? %>
  <% posts.each do |post| %>
    <%# Nous affichons chaque post %>
    <%= link_to post_path(post), data: { turbo_frame: "_top" }, class: "group block" do %>
      <%# Nous ajoutons une bordure jaune pour les posts pro %>
      <div class="w-full rounded-xl overflow-hidden shadow-sm hover:shadow-lg transition-shadow duration-300 <%= 'border-2 border-yellow-400' if post.pro %>">
        <%# Nous affichons la vidéo si elle est présente %>
        <% if post.video_url.present? %>
          <div class="relative aspect-video rounded-t-xl overflow-hidden">
            <%# Nous affichons la miniature de la vidéo %>
            <%= image_tag youtube_thumbnail(post.video_url),
              class: "w-full h-full object-cover transition duration-300 group-hover:brightness-75" %>
```

Ensuite nous affichons une icône de lecture au centre de la miniature :

```html
            <%# Ajouter à la suite %>

            <div class="absolute inset-0 flex items-center justify-center">
              <div class="bg-white/90 rounded-full p-3 shadow-md transition-transform duration-300 group-hover:scale-110">
                <%# Icône de lecture %>
                <svg class="w-6 h-6 text-black" fill="currentColor" viewBox="0 0 20 20">
                  <path d="M6 4l10 6-10 6V4z"/>
                </svg>
              </div>
            </div>
          </div>
        <% end %>
```
Nous affichons ensuite la description du post si elle est présente :

```html
        <%# Ajouter à la suite %>

        <div class="p-4 bg-white rounded-b-xl">
          <div class="flex items-center justify-between mb-2">
            <h3 class="text-lg font-semibold text-gray-900 line-clamp-2">
              <%# Nous affichons le titre du post. Truncate veut dire qu'il coupe le texte s'il est trop long %>
              <%= truncate(post.title, length: 65) %>
            </h3>

            <%# Nous affichons un badge "PRO" si le post est pro %>
            <% if post.pro %>
              <span class="inline-block bg-yellow-300 text-yellow-900 text-xs font-semibold px-2 py-1 rounded-full">
                PRO
              </span>
            <% end %>
          </div>

          <p class="text-xs text-gray-400">
            <%= post.created_at.strftime("%B %-d, %Y") %>
          </p>
        </div>
      </div>
    <% end %>
  <% end %>
```
Enfin, si la variable `posts` est vide, nous affichons un message indiquant qu'il n'y a pas de posts à afficher :

```html
<% else %>
  <p class="text-center my-10 text-gray-500"> PAS DE POST DISPONIBLE </p>
<% end %>
```