# Elite Cars

Web app for a car rental service. Customers find a car and book it by date, and admins manage vehicles, bookings and users.

Built with React 18, TypeScript, Vite, Mantine, Tailwind CSS, React Hook Form and Zod. The API is [elite-cars-backend](https://github.com/Jeddy2023/elite-cars-backend).

## What it does

- **Browse:** vehicle search, with the search kept in the URL, and a details page for each car
- **Book:** choose pickup, drop-off and dates
- **Customer dashboard:** view and cancel bookings, and edit your profile
- **Admin dashboard:** add, edit and delete vehicles, update booking status, and view users
- **Light and dark themes**, remembered between visits

## Structure

```
src/
  api/          Axios client, which attaches the access token
  components/   admin, user, landing, features, common, layout
  hooks/        user and theme context
  pages/        landing, listing, vehicle details, sign-up
  utils/        Zod schemas, types, protected route
```

## Run it

```bash
npm install
npm run dev
```

The API address is set in `src/api/axios.ts`. To use a local backend, change `baseURL` to `http://127.0.0.1:8000/api/v1`.
