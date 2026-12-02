# Computer As A Medium
### This is a repo for the Computer As A Medium Fall 2026.
### Group Name: [Tucker Adams and Ramir Reed]
### Group Members: [Tucker Adams, Ramir Reed]
# Week 11
#Credits: - [Ramir Reed](Healthpack coding and Trap Coding)
# I messaged to the other group member through discord however I never got any response so I am submitting my work alone 
# Youtube Link (https://www.youtube.com/watch?v=0g1J6k5X8xM)
#
using UnityEngine;

public class Healthpack : MonoBehaviour
{
    public PlayerHealth playerHealth;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }
    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            playerHealth = other.GetComponent<PlayerHealth>();
            if (playerHealth.health == 100)
            {
                // Do nothing
            }
            else if (playerHealth.health <= 90)
            {
                playerHealth.health += 10;
                Destroy(gameObject); // Destroy the health pack after use
            }
        }
    }
}
#
using UnityEngine;

public class Trap : MonoBehaviour
{
    public PlayerHealth playerHealth;
    public Animator animator;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if(other.CompareTag("Player"))
        {
            playerHealth.health -= 10;
            animator.SetBool("isTrapped", true);
        }

    }

    private void OnTriggerExit2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            animator.SetBool("isTrapped", false);
        }
    }
