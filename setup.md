Step 1:Install node by
```
npm init - y
```

Step - 2: Run  the following commands
```
npm install -D tailwindcss@3 postcss autoprefixer

npx tailwindcss init -p
```
Step 3: Update tailwind confog.js file to include this line(Also include JS if working with react)
```
content: ["*.html"],
```

Step 4: Create Src/input.css in which include:
```
@tailwind base;
@tailwind components;
@tailwind utilities;
```
Step 5: Include the output.css in the HTML

Step 6: Run the following commands:
```
npx @tailwindcss/cli -i ./src/input.css -o ./src/output.css --watch
```
