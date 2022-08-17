This documentation is intended to help developers expand on **Reginald**.

## Built-in Icons

<p align="center">An image of a list of icons found in the <i>shell32.dll</i> file.</p>

<p align="center">
    <img src="https://user-images.githubusercontent.com/70548443/185008315-4fd9e3b8-a33b-44b6-8d0d-edeed7cf12cf.jpg"
         width="900">
</p>

## Object Model Concept

```mermaid
flowchart TB
    A["Object Model"] --> B["Single Result"] & C["Multiple Results"]
    B --> D["Key Input"] & E["Input"]
    C --> F["Key Input"]
```