![Flora Archive animated project card](docs/assets/flora-banner.svg)

# Flora Archive

A classroom **DBMS project** built around a searchable flower encyclopedia. Visitors explore species and view catalog analytics. Researchers sign in to add, edit, and delete flower records and maintain the classifications behind the catalog.

**Java 17+** · **Jakarta Servlets and JSP** · **JDBC** · **MySQL 8** · **Tomcat 10.1** · **Bootstrap 5 and Chart.js**

[Quick start](#quick-start) · [ER diagram](#er-diagram) · [How it works](#how-it-works) · [Demo walkthrough](#demo-walkthrough)

## What you can do

| Visitor | Researcher |
| --- | --- |
| Search 99 seeded flower records by common name, scientific name, or family | Sign in and create, update, or delete flower records |
| Filter by family, season, habitat, country, color, or tag | Assign classifications and upload JPG or WebP images |
| Open species profiles and browse catalog analytics | Add entries to the classification lists |

## ER diagram

```mermaid
erDiagram
    direction LR
    FLOWER_FAMILIES ||..o{ FLOWERS : classifies
    SEASONS ||..o{ FLOWERS : describes_bloom
    RESEARCHERS o|..o{ FLOWERS : creates
    FLOWERS ||--o{ FLOWER_HABITAT : has
    HABITATS ||--o{ FLOWER_HABITAT : links
    FLOWERS ||--o{ FLOWER_COUNTRY : has
    COUNTRIES ||--o{ FLOWER_COUNTRY : links
    FLOWERS ||--o{ FLOWER_COLOR : has
    COLORS ||--o{ FLOWER_COLOR : links
    FLOWERS ||--o{ FLOWER_TAG : has
    TAGS ||--o{ FLOWER_TAG : links
    FLOWERS {
        int flower_id PK
        varchar common_name UK
        varchar scientific_name UK
        int family_id FK
        int season_id FK
        int created_by FK "nullable"
    }
    FLOWER_FAMILIES {
        int family_id PK
        varchar family_name UK
    }
    SEASONS {
        int season_id PK
        varchar season_name UK
    }
    RESEARCHERS {
        int researcher_id PK
        varchar email UK
    }
    HABITATS {
        int habitat_id PK
        varchar habitat_name UK
    }
    COUNTRIES {
        int country_id PK
        varchar country_name UK
    }
    COLORS {
        int color_id PK
        varchar color_name UK
    }
    TAGS {
        int tag_id PK
        varchar tag_name UK
    }
    FLOWER_HABITAT {
        int flower_id PK, FK
        int habitat_id PK, FK
    }
    FLOWER_COUNTRY {
        int flower_id PK, FK
        int country_id PK, FK
    }
    FLOWER_COLOR {
        int flower_id PK, FK
        int color_id PK, FK
    }
    FLOWER_TAG {
        int flower_id PK, FK
        int tag_id PK, FK
    }
```

Every flower has one family and one blooming season. The researcher who created it is optional. Four junction tables store many-to-many relationships and use composite primary keys to prevent duplicate links. Deleting a flower cascades to its junction rows. Deleting its creator clears the researcher reference.

## How it works

JSP serves the page shell. Browser JavaScript requests JSON from Java servlets, which call JDBC data access objects to read and write MySQL. Search uses joins and filter conditions to find matching flowers. Analytics uses aggregate queries to group records by classification. Flower creation and updates write the flower and its junction rows in a single transaction.

| Path | What you'll find |
| --- | --- |
| [`src/main/java`](src/main/java) | Servlet routes, researcher authentication, JDBC queries, models, and image handling |
| [`src/main/webapp`](src/main/webapp) | JSP, JavaScript, styling, and the SQL scripts under `WEB-INF/sql` |
| [`scripts/build-war.ps1`](scripts/build-war.ps1) | Windows build script for deployment without Eclipse |
| [`docs/`](docs) | Database, setup, and architecture notes |

## Quick start

1. Install **JDK 17 or newer**, **Tomcat 10.1**, and **MySQL 8**. Download **MySQL Connector/J** separately.
2. Run [`01_schema.sql`](src/main/webapp/WEB-INF/sql/01_schema.sql), [`02_seed_data.sql`](src/main/webapp/WEB-INF/sql/02_seed_data.sql), and [`03_verify_database.sql`](src/main/webapp/WEB-INF/sql/03_verify_database.sql) in order against a fresh local MySQL database. Apply the seed once and verify that the flower count is **99**.
3. Set the Tomcat process environment variables `FLOWER_DB_USER` and `FLOWER_DB_PASSWORD`. Set `FLOWER_DB_URL` if MySQL runs on a different host or port. The default address is `localhost:3306/flower_species_db`.
4. Deploy using Eclipse or build a WAR on Windows.

| Option | Deploy |
| --- | --- |
| Eclipse IDE for Enterprise Java and Web Developers | Import as an existing project, place Connector/J in `src/main/webapp/WEB-INF/lib/`, configure the **Apache Tomcat v10.1** runtime, and choose **Run As → Run on Server**. |
| PowerShell | Run the build command below, then copy `build/Flower_species.war` to Tomcat's `webapps/` and start Tomcat with exploded deployment enabled. |

```powershell
./scripts/build-war.ps1 -TomcatHome 'C:\path\to\tomcat' -ConnectorJar 'C:\path\to\mysql-connector-j.jar'
```

Open [http://localhost:8080/Flower_species/](http://localhost:8080/Flower_species/). See the [full setup guide](docs/FULL_PROJECT_SETUP.md) for Tomcat configuration and the [image filename list](docs/FLOWER_IMAGE_NAMES.md) for optional local photos. The app shows a placeholder when a photo is missing.

## Demo walkthrough

1. Search for **Lotus**, open its profile, and check its family, habitats, and tags.
2. Open **Analytics** to see how the catalog is distributed across classifications.
3. Sign in with the researcher account created during your local database setup.
4. Create a test flower, attach a classification, edit the record, and delete it. Return to search to confirm the record has disappeared.

The seeded researcher account is for local classroom demos. Uploaded images are stored in the exploded Tomcat app directory, so copy them out before redeploying if you want to keep them.

## Project team

| Team Member | Contribution |
| :--- | :--- |
| **Mohammed Hassaan** | **Frontend:** Styled with Bootstrap 5 and JavaScript, using Chart.js to render catalog analytics. |
| **Mohammad Muneeb** | |
| **Mohammad Umair Z** | Prepared seed data, supported catalog browsing, and checked that analytics matched the database |
| **Mohammed Zayid Khan** | |
| **Mohammed Hassaan** | Styled the frontend with Bootstrap 5 and JavaScript and visualized catalog analytics with Chart.js. |
| **Mohammad Muneeb** | Helped connect researcher forms to the backend and tested adding, editing, and deleting records. |
| **Mohammad Umair Z** | |
| **Mohammed Zayid Khan** | Developed the Java and MySQL backend for researcher sign-in, catalog updates, and analytics. |

