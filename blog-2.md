# blog-2.md

# How Generics and OOP Principles Improve TypeScript Code Quality

## Introduction
TypeScript এ Generics এবং OOP (Object-Oriented Programming) ব্যবহার করলে code reusable, scalable এবং maintainable হয়। এখানে এই concepts গুলো সহজভাবে বুঝবো।

---

## How Generics make code reusable
Generics allow করে এমন function বা component বানাতে যেটা যেকোনো type handle করতে পারে কিন্তু type safety বজায় থাকে।

Example:
```ts
function identity<T>(value: T): T {
  return value;
}

## Conclusion

Generics এবং OOP principles TypeScript code কে আরও reusable, safe এবং scalable করে তোলে। এগুলো ব্যবহার করলে large project manage করা সহজ হয়।