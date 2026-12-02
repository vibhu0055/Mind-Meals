# MindMeals — Smart Meals, Healthy Minds

MindMeals is a school nutrition and health management platform that brings student health records, meal analysis and nutrition monitoring together in one place. It is designed to help schools spot nutritional gaps early and make meal planning more informed.

## What it does

- **Role-based access:** Separate workflows and dashboards for Admins, Principals, Teachers and Parents.
- **Student health tracking:** Maintain student records, record height and weight, calculate BMI and flag students who may need attention.
- **Ingredient-based meal analysis:** Teachers can log meals by ingredients. The backend calculates nutritional values using **IFCT 2017** food-composition data.
- **RDA and PM-POSHAN checks:** Compare meal nutrition with age- and gender-specific **ICMR-NIN RDA 2020** values, class-wise requirements and PM-POSHAN calorie/protein standards. This helps highlight gaps instead of treating every student group the same.
- **Nutrition insights:** View provided-versus-required comparisons, nutrient adequacy, meal scores and deficiency indicators for nutrients such as calories, protein, iron, calcium and fibre.
- **AI-assisted recommendations:** Google Gemini is integrated to provide dietary suggestions based on the nutrition context.
- **Health alerts and reporting:** Includes vaccination tracking/alerts, dashboards and reports to support follow-up by school staff and parents.

## Tech stack

| Frontend | Backend | Data & integrations |
|---|---|---|
| React 19, Vite, Tailwind CSS 4, React Router, Axios, Recharts | Node.js, Express 5, PostgreSQL, `pg`, JWT, bcrypt | IFCT 2017, ICMR-NIN RDA 2020, Google Gemini, Nodemailer, Twilio |

The application follows a client → API/middleware → controller/service → PostgreSQL flow. Authentication uses JWT, with passwords hashed using bcrypt and access controlled by user role.

## Run locally

**Prerequisites:** Node.js 18+ and PostgreSQL 14+.

1. Clone the repository and configure the backend environment in `server/.env` with the required PostgreSQL, JWT and third-party service credentials.
2. Set up the backend:

   ```bash
   cd server
   npm install
   npm run dbsetup
   npm run seed
   npm run dev
   ```

3. In a second terminal, start the frontend:

   ```bash
   cd web
   npm install
   npm run dev
   ```

The backend scripts initialise the database and import the IFCT food data. The frontend runs through Vite; use the local URL printed in the terminal.

## Validation

The project report records **156 successful tests out of 159 (98.1%)** across nine modules, including authentication, student records, meal management, BMI, nutrition analysis and AI recommendations.
