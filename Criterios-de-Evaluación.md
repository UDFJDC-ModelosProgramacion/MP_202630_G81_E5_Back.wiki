## Modelo UML

---

##


---

## Glosario de términos 
1. **Person:** Superclass grouping common contact data for anyone interacting with the system (adopter or veterinarian), avoiding duplicated attributes.

2. **Shelter:** Organization that registers available pets, manages its veterinary team, and coordinates the adoption process.

3. **Pet:** Animal available or previously available for adoption, with its biological and behavioral profile.

4. **Species:** Controlled catalog of species (dog, cat, etc.) used to standardize advanced search filters.

5. **Media:** Represents a single photo or video linked to a shelter or a pet; exists to avoid modeling a list-type attribute.

6. **Veterinarian:** Shelter professional responsible for the medical follow-up of one or several adoptions.

7. **LifeEvent:** Relevant fact in a pet's history (accident, illness, surgery, shelter intake, etc.).

8. **VaccinationRecord:** History of vaccines applied and upcoming due dates for a specific pet.

9. **Adopter:** Person interested in adopting, who can request a trial cohabitation, write reviews, and send messages.

10. **Adoption:** Formal process linking a pet with an adopter, with an assigned veterinarian for post-adoption follow-up. 