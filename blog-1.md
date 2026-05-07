# blog-1.md

# Why `any` is a Type Safety Hole and Why `unknown` is Safer

## Introduction
TypeScript এর main goal হলো type safety নিশ্চিত করা। কিন্তু `any` ব্যবহার করলে সেই safety নষ্ট হয়ে যায়। এখানে বুঝবো কেন `any` dangerous এবং কেন `unknown` safer, এবং type narrowing কীভাবে কাজ করে।

---

## Why `any` is dangerous
`any` মানে হলো TypeScript কে বলা হচ্ছে “আমি যেকোনো type ব্যবহার করতে পারি”।

এর সমস্যা হলো:
- Type checking বন্ধ হয়ে যায়
- Runtime error হওয়ার chance বেড়ে যায়
- Code unpredictable হয়ে যায়

Example:
```ts
let data: any = "Hello";
data = 10;
data.toUpperCase(); // runtime error (number এ string method কাজ করবে না)

## Conclusion

any ব্যবহার করা dangerous কারণ এটা type safety নষ্ট করে। অন্যদিকে unknown safer কারণ এটা type check করতে বাধ্য করে। তাই TypeScript এ unknown বেশি recommended।