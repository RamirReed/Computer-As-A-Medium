# Computer As A Medium
### Final Assignment
### Group Members: [Ramir Reed]
### Youtube link: https://youtu.be/bmdy6KqshZo
### My biggest challenge so far has been just on learning the basics of the code and what will break which codes and what sections of code have to be in what order. 
### I can see myslef continuing to work on this by creating multiple scenes and a teleport point to allow travel between the worlds. I want this to be a dream like game where you move from place to place clearing enemies to help the child sleep. 
### Major Mod: SpeedBoost - Pressing and holding T allows for a speed boost for a limited time which is reflected in the stamina bar. 
using UnityEngine;
using UnityEngine.InputSystem;
using UnityEngine.UI;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed;
    private float speedX = 0f;
    private float speedY = 0f;
    public Rigidbody2D rb;

    public PlayerMana playerMana;

    public SpriteRenderer spriteRenderer;
    public Sprite bearup;
    public Sprite beardown;
    public Sprite bearleft;
    public Sprite bearright;

    public Image turboBar; // Reference to the UI Image representing the turbo bar
    public float turboDuration = 2f;      // How long turbo can be used
    public float turboCooldown = 3f;      // How long until turbo refills
    private float turboTimer = 0f;        // Counts down while turbo is active
    private bool turboAvailable = true;   // Can turbo be used?


    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        Movement();
    }

    void Movement()
    {

        // Horizontal Movement
        if (Keyboard.current.aKey.isPressed)
        {
            speedX = -moveSpeed;
            transform.localScale = new Vector3(-0.3f, 0.3f, 0.3f);
        }
        else if (Keyboard.current.dKey.isPressed)
        {
            speedX = moveSpeed;
            spriteRenderer.sprite = bearright;
            transform.localScale = new Vector3(0.3f, 0.3f, 0.3f);
        }
        else
        {
            speedX = 0;
        }

        //Turbo Movement
        if (Keyboard.current.tKey.isPressed && turboAvailable)
        {
            speedX *= 2;
            speedY *= 2;

            turboTimer += Time.deltaTime;

            if (turboTimer >= turboDuration)
            {
                turboAvailable = false;
            }
        }
        else
        {
            // TURBO COOLDOWN
            if (!turboAvailable)
            {
                turboTimer -= Time.deltaTime;

                if (turboTimer <= -turboCooldown)
                {
                    turboAvailable = true;
                    turboTimer = 0f;
                }
            }
        }

        // UPDATE TURBO BAR
        if (turboAvailable)
        {
            turboBar.fillAmount = 1f - (turboTimer / turboDuration);
        }
        else
        {
            float cooldownProgress = Mathf.Clamp01(-turboTimer / turboCooldown);
            turboBar.fillAmount = cooldownProgress;
        }

        // Vertical Movement
        if (Keyboard.current.wKey.isPressed)
        {
            speedY = moveSpeed;
            spriteRenderer.sprite = bearup;
        }
        else if (Keyboard.current.sKey.isPressed)
        {
            speedY = -moveSpeed;
            spriteRenderer.sprite = beardown;
        }
        else
        {
            speedY = 0;
        }

        rb.linearVelocity = new Vector2(speedX, speedY);
    }
}
### Minor Mod: Enemy Behavior - I added a chase function to the enemy as well as allowing for them to deal damage to the player on contact. 

using UnityEngine;

public class Enemy : MonoBehaviour
{
    public int enemyHealth = 10;
    public float moveSpeed = 1f;
    public float chaseRange = 2f;
    public PlayerHealth playerHealth;


    private Transform player;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        // Find the player object in the scene
        player = GameObject.FindGameObjectWithTag("Player").transform;
    }

    // Update is called once per frame
    void Update()
    {
        Death();
        ChasePlayer();
    }

    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            playerHealth.health -= 10;
        }
    }

    void Death()
    {
        if (enemyHealth <= 0)
        {
            Destroy(gameObject);
        }
    }
    void ChasePlayer()
    {
        if (player != null)
        {
            float distance = Vector2.Distance(transform.position, player.position);
            if (distance <= chaseRange)
            {
                // Move towards the player
                transform.position = Vector2.MoveTowards(transform.position, player.position, moveSpeed * Time.deltaTime);
            }
        }
    }
}

