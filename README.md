# Awesome LaTeX Template

✨ A lightweight, well-structured collection of LaTeX templates for academic and everyday documents.

## 🧪 Testing & Examples

### 1. Copy template

```shell
cp template/month.tex test/
```

### 2. Compile samples

```shell
cd test && xelatex --output-dir=build *.tex
```

### 3. Inspect logs

```shell
ls test/build/*.log
```

## 🛠️ Local Usage

### 1. Clone repository

```shell
git clone https://github.com/your-account/Awesome-Latex-Template.git
```

### 2. Enter project

```shell
cd Awesome-Latex-Template
```

### 3. Prepare working directory

```shell
mkdir -p tex && cp template/month.tex tex/
```

### 4. Edit template

Open `tex/month.tex` (or rename as needed) and adjust sections, colors, and fonts.

### 5. Compile locally

```shell
cd tex && xelatex --output-dir=build month.tex
```

## 📁 Repository Structure

- `template/`: Core template files.
- `test/`: Test cases and build outputs.
- `README.md`: This documentation.

## 🤝 Contributing

- Feel free to open issues or pull requests with your improvements.
- Please confirm the templates compile with `xelatex` before submitting.
