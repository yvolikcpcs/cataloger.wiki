1. Generate new project via vite.

`npm create vite@latest cataloger -- --template react-ts`

2. Adding folders for basic Typescript structure.

./src/data - mocked data for entities.
./src/types - Book, Car, Painting

```js
export interface Book {
  id: number;
  title: string;
  author: string;
  year: number;
}

export interface Car {
  id: number;
  brand: string;
  model: string;
  year: number;
  mileage: number;
  fuelType: FuelType;
  isUsed: boolean;
}

export interface Painting {
  id: number;
  title: string;
  artist: string;
  year: number;
  medium: string;
  style?: string;
  dimensions: Dimensions;
  location?: string;
}
```

./src/types/shared
```js
export type FuelType = 'gasoline' | 'diesel' | 'electric' | 'hybrid';

export type Dimensions = {
  width: number;
  height: number;
};
```