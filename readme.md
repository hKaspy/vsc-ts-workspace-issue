# How to reproduce

1. Clone
2. Run `npm install`
3. Run `npm run build:lib`
4. Run `npm run build:app`, get an error:

```
PS C:\dev\ts-workspace-bug-repro> npm run build:app

> ts-workspace-bug-repro@0.0.1 build:app
> tsc -b apps/app-one/tsconfig.json

apps/app-one/src/main.ts:3:1 - error TS2554: Expected 3 arguments, but got 2.

3 funcJsPlain(1, 2);
  ~~~~~~~~~~~

  libs/lib-one/out-tsc/src/funcJs.d.ts:1:45
    1 export function funcJsPlain(a: any, b: any, c: any): any;
                                                  ~~~~~~
    An argument for 'c' was not provided.

apps/app-one/src/main.ts:5:1 - error TS2554: Expected 3 arguments, but got 2.

5 funcJsJsdoc(1, 2);
  ~~~~~~~~~~~

  libs/lib-one/out-tsc/src/funcJs.d.ts:8:51
    8 export function funcJsJsdoc(a: number, b: number, c: number): number;
                                                        ~~~~~~~~~
    An argument for 'c' was not provided.


Found 2 errors.
```

5. Open the file `apps/app-one/src/main.ts`
6. See only one error, on `funcJsJsdoc(1, 2);`

![Screenshot of the single error](image.png)