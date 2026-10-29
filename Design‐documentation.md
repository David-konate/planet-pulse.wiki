# Design Documentation

We design one feature at a time, after the PO confirms the rules and before any code. The trainer approves each design.

## By feature

<!--- note for developper who pass by when they choose a feature to do: add your own row with your feature, and add the TODO for every column, DONE when it's validated of course ---->

| Ticket | Rules confirmed | Zoning/Wireframe | Dictionary | MCD | MLD | Approved |
|---|---|---|---|---|---|---|
| Import countries | DONE | DONE | DONE | DONE | DONE | DONE |
| List countries | DONE | DONE | X | X | X | DONE |
| Create monitoring note | DONE | DONE | X | DONE | DONE | DONE |
| Add indicator values | DONE | DONE | DONE | DONE | DONE | DONE |
| Add target values | DONE | DONE | X | DONE | DONE | DONE |

#  Graphic Design Guidelines

## 1. Visual Identity

PlanetPulse's visual identity is inspired by nature, environmental sustainability, and technology. The design should be modern, consistent, and user-friendly.

<img width="582" height="323" alt="visual-identity" src="https://github.com/user-attachments/assets/df66e6aa-63f9-45c4-833c-8f724575277d" />


## 2. Color Palette

| Color            | Purpose                      | HEX Code |
|------------------|------------------------------|----------|
| Primary color    | Main interface elements      | #TODO    |
| Secondary color  | Supporting elements          | #TODO    |
| Accent color     | Highlights and important actions | #TODO |
| Background color | Page backgrounds             | #TODO    |
| Text color       | Main text and headings       | #TODO    |


 <img width="658" height="358" alt="color-palette" src="https://github.com/user-attachments/assets/6dfd805d-9f7a-4230-b06e-04624aa32c89" />

## 3. Typography

<img width="623" height="323" alt="police" src="https://github.com/user-attachments/assets/3282558f-9673-4aff-811a-6693c6d41655" />

Typography must ensure readability and consistency throughout the application.

- **Headings:** Clearly distinguish page titles and section headings.
- **Body text:** Use a readable font with comfortable spacing.
- **Data and indicators:** Display numerical information clearly and consistently.

## 4. UI Components

All interface components should follow consistent visual rules.

- **Buttons:** Use consistent styles according to their purpose.
- **Forms:** Provide clear labels and accessible input fields.
- **Cards:** Organize country information and environmental indicators.
- **Icons:** Use a consistent icon style with recognizable symbols.
- **Navigation:** Keep navigation simple and predictable.

## 5. Design Principles

- Maintain consistency across all application pages.
- Use the defined color palette and typography.
- Ensure sufficient contrast between text and backgrounds.
- Prioritize readability and accessibility.
- Design responsive interfaces for different screen sizes.
- Present environmental data in a clear and understandable way.

## 6. Implementation

The development team should apply these guidelines consistently across the application to maintain a coherent visual identity and user experience.

# Zoning and Wireframes 

 Use the shared design tool

[excalidraw](https://excalidraw.com/#room=fe8fa5e8f81d54724614,ufESVd8FA-ucW9j2qA8G4A).

 ### Header

<img width="404" height="109" alt="header" src="https://github.com/user-attachments/assets/a7f5ff67-744d-4540-9ebc-92f14799192f" />

 ### Import Countries button

<img width="404" height="109" alt="import-countries" src="https://i77.servimg.com/u/f77/19/56/54/71/import10.png" />

 ### List of Countries
<img width="350" height="352" alt="List-of-countries (2)" src="https://github.com/user-attachments/assets/b35585c3-1dd8-40f0-b8ba-fe182e07d3e5" />


### Add indicator

<img width="692" height="607" alt="wireframe" src="https://github.com/user-attachments/assets/b502512e-c2cb-4d04-a260-ada6b118d3fc" />


- Tables and columns are, in English, in `snake_case`.
- Each feature adds its entities to the global model and does not redefine another ticket's entities.
- We write down and justify every decision.
