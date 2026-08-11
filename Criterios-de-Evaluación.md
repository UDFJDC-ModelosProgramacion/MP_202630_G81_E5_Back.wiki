## UML

---

##


---

## Glossary of terms 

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

11. **TrialCohabitation:** Temporary period in which the adopter lives with the pet before confirming the final adoption.

12. **Return:** Record that an adopted pet was returned to the shelter, with the associated reason.

13. **Review:** Comment and rating an adopter leaves about their adoption experience. 

14. **Message:** Direct communication between the adopter and the shelter to resolve questions or coordinate visits. 

15. **Notification:** 	System-generated automatic alert (vaccine reminder, cohabitation appointment, etc.), distinct from manual messaging.

16. **ShelterEvent:** Activity organized by the shelter, such as adoption fairs, workshops, or vaccination campaigns.


---

## Questions for the client

1. Is trial cohabitation mandatory before every adoption, or can each shelter decide case by case whether it applies?

2. Can the same veterinarian be assigned to adoptions from different shelters, or only to those of their own shelter?

3. If a pet is returned and later adopted again, is the medical/vaccination history kept or reset?

4.Is there an "adoption request" step that must be approved before starting cohabitation or the formal adoption, or does the process start directly?

