# Aura Farmer 🌾

Aura Farmer is a feature-rich, console-based Java RPG and economy game where players farm, earn, and manage "Auras" (the in-game currency). 

## 🌟 Features

* **Authentication System**: Secure user registration and login functionality.
* **Dynamic Economy & Careers**: Find jobs, work shifts to earn a salary, and build your wealth.
* **Passive & Active Commands**: Perform various actions to earn Auras:
  * `dig`, `search`, `hunt`, `fish`, `beg`, `clean`, and even `crime`!
* **Marketplace**: Buy and sell tools and items to aid you in your Aura-farming journey.
* **Gambling Casino**: Test your luck with mini-games like slots, coin flips, and twin rolls.
* **Social Hub**: Interact with other players, view global leaderboards, or take the risky path and attempt to rob them.
* **Arena**: Engage in competitive PvP matches against other players within a set time limit to see who can earn the most Auras.

## 🛠️ Technologies Used
* **Java**: Core application logic and console UI.
* **MySQL**: Persistent storage for users, inventory, jobs, and arena matches.

## 🚀 Getting Started

### Prerequisites
* Java JDK (8 or higher recommended)
* MySQL Server
* MySQL JDBC Driver (`mysql-connector-j`)

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/faizali113/Aura-Farmer.git
   ```

2. **Database Setup:**
   * Open your MySQL client (e.g., MySQL Workbench, phpMyAdmin).
   * Import and execute the SQL script located at `DatabaseSQL/AuraFarmerDB.sql` to generate the required schema and initial data.

3. **Configure Database Credentials:**
   * Navigate to `aurafarmer_final/src/main/java/com/aurafarmer/db/DatabaseManager.java`.
   * Update the database connection variables (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`) to match your local or remote MySQL setup. 
   *(Note: You can uncomment the Railway.app credentials to use a cloud database if it is currently active, or stick to the localhost variables for local development).*

4. **Add Dependencies:**
   * Ensure the `mysql-connector-j` JAR file is added to your project's classpath/libraries.

5. **Compile and Run:**
   * Compile the Java files using your preferred IDE (like IntelliJ IDEA) or via the command line.
   * Run the main class: `com.aurafarmer.Main`.

## 🎮 How to Play

Upon running the application, you will be greeted with the Main Menu where you can **Login** or **Register**. 
Once logged in, use the numbered menus to navigate to different hubs (Careers, Gamble, Marketplace, Social, Arena) or type the name of an action (e.g., `dig`, `hunt`) to start earning Auras!

Enjoy farming your Auras! 🌾
