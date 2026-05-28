# PixelGrove - CJ7YGFZ

![PixelGrove Banner](https://via.placeholder.com/1200x300/2a9d8f/ffffff?text=PixelGrove+-+Unleash+Your+Creativity)

## About the Project

Welcome to **PixelGrove - CJ7YGFZ**, a vibrant and dynamic online sanctuary designed for digital artists, photographers, illustrators, and art enthusiasts from across the globe. Our mission is to cultivate a thriving community where creativity blossoms, inspiration flows freely, and digital masterpieces find their audience. PixelGrove is more than just a platform; it's a testament to the power of shared artistry, built with the robust and elegant Ruby on Rails framework.

### The Vision Behind PixelGrove

In an increasingly digital world, artists need a dedicated space to showcase their work, connect with peers, and draw inspiration from an endless well of talent. PixelGrove was conceived to fill this need, providing a sophisticated yet intuitive environment where the art takes center stage. We envision a future where every digital artist, from the budding enthusiast to the seasoned professional, has a home to share their unique vision, receive constructive feedback, and be part of a supportive, global art family. The unique identifier **CJ7YGFZ** serves as our internal project code, signifying this specific iteration's commitment to innovation, stability, and artistic freedom.

### What Makes PixelGrove Special?

PixelGrove stands out by prioritizing the artist and the art itself. We've meticulously crafted a user experience that is both visually appealing and highly functional. Our commitment to high-quality image presentation, intuitive navigation, and powerful community features ensures that both creators and curators have an unparalleled experience.

### Technology Stack: Ruby on Rails at its Core

PixelGrove is proudly powered by **Ruby on Rails**, a testament to our commitment to maintainable code, rapid development, and a secure, scalable foundation.
*   **Ruby on Rails:** The robust web application framework providing the backbone for our MVC architecture, RESTful APIs, and efficient development cycles.
*   **PostgreSQL:** Our reliable and scalable relational database, ensuring data integrity and powerful querying capabilities for storing user profiles, artwork metadata, and interactions.
*   **Active Storage:** Seamlessly handling image uploads, transformations, and cloud storage integrations (e.g., AWS S3, Google Cloud Storage) for all artworks.
*   **Redis:** Employed for caching, background job processing (via Sidekiq), and real-time features to enhance performance and user experience.
*   **Stimulus.js & Turbo (Hotwire):** For delivering a modern, reactive, and fast front-end experience with minimal JavaScript, leveraging Rails' strengths.
*   **Tailwind CSS:** For a utility-first CSS framework, enabling rapid UI development and a consistent design system.
*   **Devise:** For secure, flexible, and comprehensive user authentication and authorization.
*   **Sidekiq:** For efficient processing of background jobs, such as image resizing, notification sending, and data processing, keeping the main application responsive.

## Key Features

PixelGrove is packed with features designed to empower artists and engage enthusiasts:

### 1. Robust User Profiles & Authentication
*   **Secure Authentication:** Powered by Devise, ensuring secure user registration, login, and password management.
*   **Customizable Profiles:** Artists can personalize their profiles with avatars, cover images, bios, social media links, and a curated portfolio showcase.
*   **Activity Feeds:** Each user profile features an activity feed displaying their uploads, liked artworks, comments, and interactions.
*   **Follow/Unfollow System:** Connect with your favorite artists and build a personalized feed of new art.

### 2. Intuitive Artwork Upload & Management
*   **Multi-format Support:** Upload high-resolution images (JPEG, PNG, GIF, SVG, etc.) with automatic optimization and resizing.
*   **Rich Metadata:** Add comprehensive titles, descriptions, categories, and tags to make your artwork discoverable.
*   **Privacy Controls:** Choose to make your artwork public, private, or accessible only via a direct link.
*   **Version Control (Planned):** A future feature allowing artists to upload updated versions of their artwork while retaining previous iterations.
*   **Watermarking (Optional):** Artists can opt to have a subtle watermark applied to their public images to protect their work.

### 3. Dynamic Discovery & Exploration
*   **Advanced Search:** Utilize powerful search capabilities to find artworks by keywords, artists, tags, categories, and colors.
*   **Curated Galleries & Collections:** Explore editor-picked selections, thematic collections, and user-created galleries.
*   **Trending & Popular Sections:** Discover what's hot and currently captivating the community.
*   **Category-based Browsing:** Navigate through diverse art categories like Digital Painting, Photography, Illustration, 3D Art, Abstract, and more.
*   **Tag Cloud/Explorer:** Visually explore popular tags and delve deeper into specific artistic themes.

### 4. Engaging Community Interaction
*   **Comments & Critiques:** Leave thoughtful comments and receive feedback on artworks.
*   **Likes & Favorites:** Show appreciation for artworks and curate your personal collection of favorites.
*   **Direct Messaging (DM):** Connect privately with other artists and collaborators.
*   **Notifications System:** Real-time notifications for new followers, likes, comments, and direct messages, ensuring you never miss an interaction.
*   **Share Functionality:** Easily share artworks to social media platforms directly from PixelGrove.

### 5. Performance & Scalability
*   **Optimized Image Delivery:** Fast loading of images thanks to Active Storage's intelligent processing and CDN integration.
*   **Caching Layers:** Extensive caching with Redis to ensure quick response times and reduce database load.
*   **Background Job Processing:** Sidekiq handles heavy tasks asynchronously, keeping the user interface smooth and responsive.

### 6. Responsive & Accessible Design
*   **Mobile-First Approach:** A fluid and responsive design ensures a seamless experience across desktops, tablets, and mobile devices.
*   **Accessibility Standards:** Committed to following WCAG guidelines to make PixelGrove usable by everyone.

### 7. Administration & Moderation Tools
*   **Admin Dashboard:** A dedicated interface for site administrators to manage users, artworks, categories, and content moderation.
*   **Reporting System:** Users can report inappropriate content or behavior, which is then reviewed by moderators.

## Installation

To get PixelGrove - CJ7YGFZ up and running on your local development machine, follow these steps.

### Prerequisites

Ensure you have the following installed:
*   **Ruby:** Version `~> 3.1.x`
*   **Rails:** Version `~> 7.0.x`
*   **PostgreSQL:** Version `~> 14.x`
*   **Node.js:** Version `~> 18.x`
*   **Yarn:** Version `~> 1.x`
*   **ImageMagick:** Required for image processing (Active Storage variants).
    *   **macOS (Homebrew):** `brew install imagemagick`
    *   **Ubuntu/Debian:** `sudo apt-get install imagemagick`
*   **Redis:** Version `~> 6.x`
    *   **macOS (Homebrew):** `brew install redis`
    *   **Ubuntu/Debian:** `sudo apt-get install redis-server`

### Step-by-Step Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-github-username/pixelgrove-cj7ygfz.git
    cd pixelgrove-cj7ygfz
    ```

2.  **Install Ruby Dependencies:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    ```

4.  **Database Setup:**
    Ensure your PostgreSQL server is running.
    ```bash
    rails db:create
    rails db:migrate
    rails db:seed  # Optional: Populates the database with some initial data (e.g., categories, admin user)
    ```

5.  **Environment Variables:**
    PixelGrove uses environment variables for sensitive data (API keys, secrets). Create a `.env` file in the root directory of the project. A `.env.sample` is provided for reference.
    ```bash
    cp .env.sample .env
    ```
    Edit the `.env` file and fill in the necessary values. **Crucially**, set `SECRET_KEY_BASE` to a strong, random value (you can generate one with `rails secret`).
    ```ini
    # .env example
    RAILS_ENV=development
    DATABASE_URL=postgres://localhost/pixelgrove_cj7ygfz_development
    REDIS_URL=redis://localhost:6379/0

    # Generate a strong key with: rails secret
    SECRET_KEY_BASE=YOUR_GENERATED_SECRET_KEY_BASE_HERE

    # Optional: AWS S3 configuration for Active Storage (if not using local storage)
    # AWS_ACCESS_KEY_ID=your_aws_access_key_id
    # AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
    # AWS_REGION=your_aws_region
    # AWS_BUCKET_NAME=your_aws_bucket_name
    ```
    *Note: For local development, Active Storage defaults to disk storage unless configured otherwise.*

6.  **Start Redis Server:**
    Ensure your Redis server is running, as it's used for caching and Sidekiq.
    ```bash
    redis-server
    ```
    (You might need to open a new terminal tab for this, or run it as a background process.)

7.  **Start Sidekiq (Background Jobs):**
    Open a new terminal tab in the project directory and start Sidekiq.
    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```
    This will process background jobs like image resizing and email notifications.

8.  **Start the Rails Server:**
    In your main terminal tab, start the Rails web server.
    ```bash
    rails s
    ```

9.  **Access the Application:**
    Open your web browser and navigate to: `http://localhost:3000`

    You should now see the PixelGrove - CJ7YGFZ homepage!

### Running Tests

To ensure everything is working correctly and before making any contributions, run the test suite:
```bash
rails test
```
(If using RSpec: `bundle exec rspec`)

## Contributing

We wholeheartedly welcome and encourage contributions to PixelGrove - CJ7YGFZ! Whether it's reporting a bug, suggesting a new feature, improving documentation, or submitting code, your efforts help make PixelGrove a better platform for everyone.

### Our Philosophy

PixelGrove is built on the spirit of community and collaboration. We believe that by working together, we can create an exceptional platform that truly serves the needs of digital artists. We aim for a respectful, inclusive, and positive environment for all contributors.

### How to Contribute

There are several ways you can contribute to PixelGrove:

1.  **Report Bugs:** If you find a bug, please open an issue on our [GitHub Issues page](https://github.com/your-github-username/pixelgrove-cj7ygfz/issues). Provide a clear, detailed description of the bug, steps to reproduce it, expected behavior, and screenshots if applicable.
2.  **Suggest Features:** Have an idea for a new feature or an improvement to an existing one? We'd love to hear it! Open an issue on GitHub, detailing your suggestion and why you think it would benefit PixelGrove.
3.  **Improve Documentation:** Good documentation is vital. If you spot an error, an unclear explanation, or have ideas for making our README, wikis, or code comments better, please submit a pull request!
4.  **Submit Code:** This is where you can make a direct impact on the codebase.

### Code Contribution Guidelines

To ensure a smooth and efficient contribution process, please follow these guidelines when submitting code:

1.  **Fork the Repository:** Start by forking the `pixelgrove-cj7ygfz` repository to your GitHub account.
2.  **Create a Feature Branch:**
    *   Clone your forked repository: `git clone https://github.com/your-github-username/pixelgrove-cj7ygfz.git`
    *   Navigate into the project directory: `cd pixelgrove-cj7ygfz`
    *   Create a new branch for your feature or bug fix: `git checkout -b feature/your-awesome-feature` or `git checkout -b bugfix/fix-that-bug`
    *   Choose a descriptive name for your branch.
3.  **Write Your Code:**
    *   Make your changes in your new branch.
    *   **Follow existing code style:** We use `RuboCop` for Ruby and `ESLint` for JavaScript. Ensure your code passes these linting checks.
    *   **Write Tests:** For any new features or bug fixes, please write corresponding tests to ensure functionality and prevent regressions. Run `rails test` frequently.
    *   **Keep commits focused:** Each commit should ideally address a single logical change.
4.  **Commit Your Changes:**
    *   Use clear and descriptive commit messages. We encourage [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) (e.g., `feat: Add new user dashboard`, `fix: Correct login redirect issue`, `docs: Update installation guide`).
    *   `git add .` (or `git add -p` for more control)
    *   `git commit -m "feat: Your descriptive commit message"`
5.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-awesome-feature
    ```
6.  **Open a Pull Request (PR):**
    *   Go to your forked repository on GitHub and click the "Compare & pull request" button.
    *   Provide a clear and detailed description of your changes in the PR.
    *   Reference any related issues (e.g., "Closes #123" or "Fixes #456").
    *   Include screenshots or GIFs for UI changes.
    *   Be prepared to address feedback and make further adjustments.

### Code of Conduct

To maintain a welcoming and inclusive environment, we expect all contributors to adhere to our Code of Conduct. While a formal document may be added in the future, for now, please conduct yourselves with respect, empathy, and professionalism towards fellow contributors and users. Harassment, discrimination, or any form of offensive behavior will not be tolerated.

Thank you for considering contributing to PixelGrove - CJ7YGFZ! Your passion and expertise are what will make this project truly exceptional. Let's build something amazing together!