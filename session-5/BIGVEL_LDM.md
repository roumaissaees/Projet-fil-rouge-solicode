# Logical Data Model (LDM) --- BIGVEL

## Entity: ACTIVITE

  ---------------------------------------------------------------------------
  Attribute         Data type         Key / Constraint  Description
  ----------------- ----------------- ----------------- ---------------------
  `id`              Integer           Primary Key (PK)  Unique identifier of
                                                        each activity.

  `image`           String            ---               Image path
                                                        representing the
                                                        activity.

  `titre`           String            ---               Activity title
                                                        (e.g. Kayak
                                                        Adventure,
                                                        Equitation, Quad).

  `description`     Text              ---               Short description of
                                                        the activity.

  `lien`            String            ---               Label or text
                                                        displayed for the
                                                        activity link
                                                        (e.g. "DECOUVRIR").
  ---------------------------------------------------------------------------

## LDM Schema

``` text
ACTIVITE
-------------------------
PK  id
    image
    titre
    description
    lien
```

## Relationships

The supplied data contains only the `ACTIVITE` entity. No foreign keys
or relationships with other entities are defined in the current JSON
data.
