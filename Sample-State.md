# Sample State

```js
{
  entities: {
        films: {
            1: {
                id: 1,
                title: "Malcolm X",
                year: 1992,
                description: "One of the most electrifying heroes of the twentieth century receives an appropriately sweeping screen biopic, rich in both historical insight and propulsive cinematic style, courtesy of visionary director Spike Lee. Built around an extraordinary performance from Denzel Washington, Malcolm X draws on the iconic civil rights leader’s autobiography to trace his journey of empowerment, from a childhood riven by white-supremacist violence to a life of petty crime to his conversion to Islam and rebirth as a fearless fighter for Black liberation, whose courage and eloquence inspired oppressed communities the world over. Impeccably crafted by Lee and his closest creative collaborators, and buoyed by commanding performances from Angela Bassett, Delroy Lindo, Al Freeman Jr., and others, this is a passionate monument to a man whose life continues to serve as a model of principled resistance.",
            },
            2: {
                id: 2,
                title: "The Adventures of Baron Munchausen",
                year: 1988,
                description: "The boundless imagination of Terry Gilliam yields a dazzling fantasy of epic proportions. Inspired by the extravagant exploits of the fabled Baron Munchausen, this spectacle—born of a famously turbulent production—follows the whimsical eighteenth-century nobleman (John Neville) as he embarks on an outlandish quest that takes him from faraway lands to the moon to the belly of a sea monster and beyond, meanwhile waging battle against a vengeful sultan and the tyranny of logic. Packed frame to frame with special effects, mischievous wit, and colorful performances—including a young Sarah Polley as the Baron’s no-nonsense sidekick—the Oscar-nominated The Adventures of Baron Munchausen is a lavish celebration of the triumph of make-believe over reality.",
            },
            3: {
                id: 3,
                title: "Wall-E",
                year: 2008,
                description: "A high-water mark of digital animation, this prescient vision of a dystopian future is packaged within a dazzling pop-science-fiction love story, making for an urgent fable for our troubled millennium. It’s the twenty-ninth century, and humans have long since fled Earth for outer space, leaving WALL•E, the last functioning trash-compacting robot, to go about the work of cleaning up a pollution-choked planet, one piece of garbage at a time. When he meets EVE, a fellow automaton sent to detect plant life, the pair are launched on an intergalactic quest to return humanity to Earth. Transporting us simultaneously back to cinema’s silent origins and light-years into the future, WALL•E is a soaring ode to the power of love and art to heal a dying world.",
            }
        },
        users: {
            12: {
                id: 12,
                email: "flougan@gmail.com",       
            },
            18: {
                id: 18,
                email: "bluegan@hotmail.com",
            }
        },
        wishlists: {
            1: {
            id: 1, 
            userId: 12,
            film_ids: [2, 3]
            }
        }
    },
    ui: {
        cartModalOpen: true/false,
        profileModalOpen: true/false,
        searchModalOpen: true/false,
        burgerModalOpen: true/false,
    },
    errors: {
        login: ["Incorrect email or password, please re-enter"],
    },
    session: { currentUserId: 18 }
    
}
