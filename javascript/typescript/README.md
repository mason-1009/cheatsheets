# TypeScript

> TypeScript is JavaScript that scales.

---

## Setup

Install the compiler and scaffold a config:

```bash
npm install --save-dev typescript
npx tsc --init        # create tsconfig.json
npx tsc               # compile using tsconfig.json
npx tsc file.ts       # compile a single file
```

A minimal `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "es2022",
    "module": "nodenext",
    "strict": true,
    "outDir": "dist"
  }
}
```

## Annotations & Inference

Types are inferred when they can be, and annotated when they can't:

```ts
let count = 0;          // inferred as number
const name = "Ada";     // inferred as "Ada" (a literal)

let city: string;       // explicit annotation
city = "London";

function add(a: number, b: number): number {
  return a + b;
}
```

`const` keeps the literal type while `let` widens it:

```ts
const a = "hi"; // type: "hi"
let b = "hi";   // type: string
```

## Primitive Types

```ts
let str: string = "text";
let num: number = 42;
let bool: boolean = true;
let big: bigint = 100n;
let sym: symbol = Symbol("key");
let nil: null = null;
let undef: undefined = undefined;
```

Types with special meaning:

```ts
let anyVal: any;         // opts out of type checking
let unknownVal: unknown; // must be narrowed before use
let nothing: never;      // no possible value

function log(message: string): void {
  console.log(message);
}
```

`unknown` is the safe counterpart to `any`:

```ts
let input: unknown = "data";

input.toUpperCase(); // error: 'input' is of type 'unknown'

if (typeof input === "string") {
  input.toUpperCase(); // OK after narrowing
}
```

## Arrays & Tuples

```ts
let list: number[] = [1, 2, 3];
let generic: Array<string> = ["a", "b"];

let tuple: [string, number] = ["age", 30];

// Optional and rest elements
let flexible: [string, number?] = ["x"];
let many: [string, ...number[]] = ["x", 1, 2, 3];

// Immutable arrays and tuples
let frozen: readonly string[] = ["a", "b"];
let pinned: readonly [number, number] = [1, 2];
```

## Objects & Interfaces

```ts
interface User {
  name: string;
  age?: number;        // optional
  readonly id: number; // cannot be reassigned
}

const user: User = { name: "Ada", id: 1 };

user.id = 2; // error: cannot assign to 'id'
```

Index signatures type arbitrary keys:

```ts
interface Scores {
  [player: string]: number;
}

const scores: Scores = { ada: 10, grace: 12 };
```

`type` aliases compose with `&`; interfaces extend with `extends`:

```ts
type Point = { x: number; y: number };
type Named = { name: string };
type LabeledPoint = Point & Named;

interface Shape { area: number; }
interface Circle extends Shape { radius: number; }
```

`satisfies` checks a value without widening its inferred type:

```ts
const config = {
  host: "localhost",
  port: 8080,
} satisfies Record<string, string | number>;

config.port; // stays number, not string | number
```

Excess property checks reject unknown keys in fresh literals:

```ts
interface Options { color: string; }

const bad: Options = { color: "red", size: 3 }; // error

const extra = { color: "red", size: 3 };
const ok: Options = extra; // OK: no check on a variable
```

## Functions

```ts
// Function type expressions
type MathOp = (a: number, b: number) => number;

const add: MathOp = (a, b) => a + b;

// Optional, default, and rest parameters
function greet(name: string, suffix = "!"): string {
  return `Hello, ${name}${suffix}`;
}

function sum(...values: number[]): number {
  return values.reduce((acc, n) => acc + n, 0);
}
```

Overloads describe several call signatures:

```ts
function parse(value: string): string[];
function parse(value: number): number[];
function parse(value: string | number): string[] | number[] {
  return typeof value === "string" ? value.split("") : [value];
}
```

`this` can be typed explicitly:

```ts
function report(this: HTMLElement, text: string): void {
  this.textContent = text;
}
```

## Unions & Narrowing

```ts
type Status = "idle" | "loading" | "done";

function widen(arg: string | number) {
  if (typeof arg === "string") {
    return arg.toUpperCase(); // string
  }
  return arg.toFixed(2);      // number
}
```

Narrowing uses `typeof`, `in`, `instanceof`, and equality:

```ts
type Cat = { meow: () => void };
type Dog = { bark: () => void };

function speak(pet: Cat | Dog) {
  if ("meow" in pet) {
    pet.meow();
  } else {
    pet.bark();
  }
}
```

Type predicates and assertion functions teach the checker:

```ts
function isString(value: unknown): value is string {
  return typeof value === "string";
}

function assertString(value: unknown): asserts value is string {
  if (typeof value !== "string") throw new Error("Not a string");
}
```

Discriminated unions narrow on a shared literal field:

```ts
type Result =
  | { kind: "ok"; value: number }
  | { kind: "error"; message: string };

function unwrap(result: Result): number {
  switch (result.kind) {
    case "ok":
      return result.value;
    case "error":
      throw new Error(result.message);
  }
}
```

## Literal Types & Enums

```ts
let direction: "north" | "south" = "north";
let dice: 1 | 2 | 3 | 4 | 5 | 6 = 4;
let yes: true = true;
```

`as const` freezes literals and tuples deeply:

```ts
const palette = ["red", "green"] as const;
// type: readonly ["red", "green"]

const settings = { theme: "dark", scale: 2 } as const;
// type: { readonly theme: "dark"; readonly scale: 2 }
```

Enums name a set of constants:

```ts
enum Direction { Up, Down, Left, Right } // 0, 1, 2, 3
enum Code { Ok = 200, NotFound = 404 }   // explicit values
const enum Speed { Slow = 1, Fast = 2 }  // inlined at compile

let heading: Direction = Direction.Up;
```

## Generics

```ts
function identity<T>(value: T): T {
  return value;
}

identity("text"); // T inferred as string

// Generic interfaces and type aliases
interface Box<T> { value: T; }
type Pair<A, B> = { first: A; second: B };

// Constraints restrict the type parameter
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

// Defaults and key constraints
function get<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

interface Response<T = unknown> { data: T; }
```

Classes can be generic too:

```ts
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }
}
```

Variance (`in`/`out`) is inferred but can be stated:

```ts
interface Producer<out T> { get(): T; }
interface Consumer<in T> { set(value: T): void; }
```

## Type Manipulation

```ts
type Person = { name: string; age: number };

// keyof -> union of property names
type Keys = keyof Person; // "name" | "age"

// typeof -> type of a value
const config = { host: "localhost", port: 8080 };
type Config = typeof config;

// Indexed access -> property types
type Age = Person["age"];           // number
type Values = Person[keyof Person]; // string | number
type Element = (string[])[number];  // string

// Conditional types
type IsString<T> = T extends string ? true : false;
type A = IsString<"x">; // true

// Inferring within conditional types
type Returned<T> = T extends (...args: never[]) => infer R ? R : never;
type B = Returned<() => number>; // number

// Mapped types remap each property
type OptionalProps<T> = { [K in keyof T]?: T[K] };
type ReadonlyProps<T> = { readonly [K in keyof T]: T[K] };

// Key remapping with `as`
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

// Template literal types build string unions
type Spacing = "sm" | "md";
type Padding = `p-${Spacing}`; // "p-sm" | "p-md"
```

## Utility Types

```ts
interface User {
  id: number;
  name: string;
  email?: string;
}

type PartialUser = Partial<User>;   // all keys optional
type RequiredUser = Required<User>; // all keys required
type ReadonlyUser = Readonly<User>; // all keys readonly

type Picked = Pick<User, "id" | "name">;
type Omitted = Omit<User, "email">;
type NameMap = Record<string, string>;

type T1 = Exclude<"a" | "b" | "c", "a">; // "b" | "c"
type T2 = Extract<"a" | "b" | "c", "a">; // "a"
type T3 = NonNullable<string | null>;    // string

class Widget { render(): string { return ""; } }
function make() { return { id: 1 }; }

type M = ReturnType<typeof make>;          // { id: number }
type P = Parameters<(a: number) => void>;  // [a: number]
type W = InstanceType<typeof Widget>;      // Widget
type Aw = Awaited<Promise<string>>;        // string
```

## Classes

```ts
class Account {
  readonly id: number;
  private balance = 0;

  constructor(id: number) {
    this.id = id;
  }

  deposit(amount: number): this {
    this.balance += amount;
    return this;
  }
}
```

Parameter properties declare and assign in one place:

```ts
class Point {
  constructor(
    public x: number,
    private y: number,
  ) {}
}
```

Abstract classes can't be instantiated directly:

```ts
abstract class Shape {
  abstract area(): number;

  describe(): string {
    return `Area: ${this.area()}`;
  }
}

class Square extends Shape {
  constructor(private side: number) { super(); }

  area(): number {
    return this.side ** 2;
  }
}
```

A class can implement an interface:

```ts
interface Serializable {
  serialize(): string;
}

class Model implements Serializable {
  serialize(): string {
    return JSON.stringify(this);
  }
}
```

## Modules & Namespaces

```ts
// math.ts
export const pi = 3.14159;
export function square(n: number): number {
  return n * n;
}
export default function cube(n: number): number {
  return n ** 3;
}

// main.ts
import cube, { pi, square } from "./math";
import type { User } from "./types";

square(pi); // 9.869...
cube(3);    // 27
```

Namespaces group related code under one global name:

```ts
namespace Geometry {
  export function area(w: number, h: number): number {
    return w * h;
  }
}

Geometry.area(2, 3); // 6
```

Declaration merging combines compatible declarations:

```ts
interface Box { width: number; }
interface Box { height: number; }

const box: Box = { width: 1, height: 2 }; // both apply
```

Module augmentation adds to an existing module:

```ts
// my-augment.d.ts
import "express";

declare module "express" {
  interface Request {
    userId?: string;
  }
}
```

## Declaration Files

`declare` describes values that exist at runtime without emitting code:

```ts
declare const VERSION: string;
declare function fetchUser(id: number): Promise<User>;

declare class Logger {
  log(message: string): void;
}
```

Ambient modules type untyped packages:

```ts
declare module "legacy-lib" {
  export function doThing(input: string): number;
}
```

A `.d.ts` file ships types beside compiled JavaScript:

```ts
// index.d.ts
export interface Config { debug: boolean; }
export function create(config: Config): void;
```

Install community types from DefinitelyTyped:

```bash
npm install --save-dev @types/node
npm install --save-dev @types/lodash
```

## Async & Promises

```ts
async function load(url: string): Promise<string> {
  const response = await fetch(url);
  return response.text();
}

// Async functions always return a Promise
const pending: Promise<string> = load("/data");
```

Typing `Promise` combinators:

```ts
const one: Promise<number> = Promise.resolve(1);

const all: Promise<[number, string]> = Promise.all([
  one,
  Promise.resolve("a"),
]);
```

`Awaited` unwraps a promise's resolved type:

```ts
type Loaded = Awaited<ReturnType<typeof load>>; // string
```

## Decorators

```ts
// A decorator factory returns the actual decorator
function sealed(target: Function) {
  Object.seal(target);
  Object.seal(target.prototype);
}

function log(
  target: object,
  key: string,
  descriptor: PropertyDescriptor,
) {
  const original = descriptor.value;
  descriptor.value = function (...args: unknown[]) {
    console.log(`Calling ${key}`);
    return original.apply(this, args);
  };
}

@sealed
class Service {
  @log
  run(): void {}
}
```

Property and parameter decorators:

```ts
function format(target: object, key: string): void {}
function inject(target: object, key: string, index: number): void {}

class Controller {
  @format label = "";

  constructor(@inject service: Service) {}
}
```

## JSX

Typed props and components (React):

```tsx
import type { ReactNode } from "react";

interface ButtonProps {
  label: string;
  onClick?: () => void;
}

function Button({ label, onClick }: ButtonProps) {
  return <button onClick={onClick}>{label}</button>;
}
```

Children are part of the props type:

```tsx
interface PanelProps {
  title: string;
  children: ReactNode;
}

function Panel({ title, children }: PanelProps) {
  return (
    <section>
      <h2>{title}</h2>
      {children}
    </section>
  );
}

const heading: JSX.Element = <h1>Hello</h1>;
```

## Compiler Options

Key options in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "es2022",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "lib": ["es2022", "dom"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "skipLibCheck": true,
    "baseUrl": ".",
    "paths": { "@app/*": ["src/*"] },
    "outDir": "dist",
    "declaration": true
  }
}
```

`strict` enables a family of checks:

```json
{
  "compilerOptions": {
    "noImplicitAny": true,
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "strictBindCallApply": true,
    "strictPropertyInitialization": true,
    "noImplicitThis": true,
    "alwaysStrict": true
  }
}
```

Command-line equivalents:

```bash
npx tsc --strict --target es2022 file.ts
npx tsc --noEmit   # type-check only
npx tsc --watch    # recompile on change
```
