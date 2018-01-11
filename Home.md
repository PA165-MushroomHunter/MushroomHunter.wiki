# Mushroom Hunter

School project for course PA165, fall 2017.

# Assignment

Goal of this project is to develop a **mushroom hunter portal** where mushroom hunters can exchange information about locations rich for mushrooms and also locations that are poor for mushrooms. The *mushroom hunter* has at least these attributes: ``first name, surname, optional personal information`` (some text description that they choose for themselves). A *forest* is another important entity in the system. It has a ``name`` and ``description`` of its locality. A *visit of the forest* is a ``relationship`` between mushroom hunter and a forest and is described by a ``date of visit and note`` (e.g. "it was very dry, no mushrooms found"). A *mushroom* has a ``name``, ``type`` (edible, unedible, poisonous). and ``interval of occurence`` in the following string format: "June - July" (month - month). The portal should contain a *catalogue of mushrooms*. The user of the portal will be able to perform *CRUD* operations on the following: *mushrooms, forests, mushroom hunters, visits*.