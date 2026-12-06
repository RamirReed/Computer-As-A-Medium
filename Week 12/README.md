# Week 12
# Youtube link: https://youtu.be/O8vGpN4DYe0

### Bullet Code
using UnityEngine;

public class Bullet : MonoBehaviour
{   
    public float speed = 10f;
    public float damage = 10f;

    public float destroyTime = 1f;

    public Rigidbody2D rb;

    void OnTriggerEnter2D(Collider2D hitInfo)
    {
        Enemy enemy = hitInfo.GetComponent<Enemy>();
        if (enemy != null)
        {
            enemy.enemyHealth -= 10;
        }
        Destroy(gameObject);
    }
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        rb.linearVelocity = transform.up * speed;
        Destroy(gameObject, destroyTime);
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}

### Try Harder UI Enumerator code
using System.Collections;
using UnityEngine;

public class GameManager : MonoBehaviour
{
    public PlayerHealth playerHealth;
    public GameObject player;
    public GameObject gameOverUI;

    public GameObject tryHarderUI;

    public PlayerMana playerMana;
    public GameObject Healthpack;
    public Healthpack healthpack;
  
    public bool isGameOver = false;

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        GameEnd();
    }

    void GameEnd()
    {
        if (playerHealth.health <= 0 && isGameOver == false)
        {
           isGameOver = true;
            StartCoroutine(BeforeEnd());
        }
    }

    IEnumerator BeforeEnd()
    {
        playerHealth.healthText.text = "Health: 0";
        player.SetActive(false);
        tryHarderUI.SetActive(true);
        yield return new WaitForSeconds(3f);
        tryHarderUI.SetActive(false);
        gameOverUI.SetActive(true);
    }
}

### weapon and firingpoint code
using UnityEngine;
using UnityEngine.InputSystem;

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
        if (Keyboard.current.tKey.isPressed)
        {
            speedX *= 2;
            speedY *= 2;      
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
