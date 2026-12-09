# Week 13
### youtube link: https://youtu.be/M783hUyCsGM
### Healthpackspawn code
using UnityEngine;
using System.Collections;

public class HealthpackSpawner : MonoBehaviour
{
    public GameObject healthpackPrefab;
    public float spawnInterval = 6f;
    public float spawnRange = 6f;
    private PlayerHealth playerHealth;

    void Start()
    {
        StartCoroutine(SpawnLoop());
        playerHealth = GameObject.FindGameObjectWithTag("Player").GetComponent<PlayerHealth>();
    }

    IEnumerator SpawnLoop()
    {
        while (true)
        {
            SpawnHealthpack();
            yield return new WaitForSeconds(spawnInterval);
        }
    }

    void SpawnHealthpack()
    {
        float x = Random.Range(-spawnRange, spawnRange);
        float y = Random.Range(-spawnRange, spawnRange);

        Vector3 pos = transform.position + new Vector3(x, y, 0f);

        Instantiate(healthpackPrefab, pos, Quaternion.identity);
    }
}
### NPC Dialogue code
### Dialogue1
using UnityEngine;
using TMPro;
using System.Collections;

public class Enemy1Dialogue : MonoBehaviour
{

    public TextMeshProUGUI dialogueText;

    public string[] dialogues =
    {
            "You were a fool for coming here!",
            "We will have the him!",
            "I know you are in trouble!",
        };

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {

    }

    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            StartCoroutine(ShowDialogue());
        }
    }
    IEnumerator ShowDialogue()
    {
        for (int i = 0; i < dialogues.Length; i++)
        {
            dialogueText.text = dialogues[i];
            //dialogueText.text = dialogues[0];
            //dialogueText.text = ;You were a fool for coming here!";

            //second time
            //dialogueText.text = dialogues[1];
            //dialogueText.text = "We will have the him.";

            //third time
            //dialogueText.text = dialogues[2];
            //dialogueText.text = "I know you are in trouble";

            yield return new WaitForSeconds(2f);
        }
        dialogueText.text = "";
    }

}
### Dialogue2
using UnityEngine;
using TMPro;
using System.Collections;

public class Enemy2Dialogue : MonoBehaviour
{

    public TextMeshProUGUI dialogueText;

    public string[] dialogues =
    {
            "I'm not sure this is my spin class!",
            "But maybe you can give me a workout!",
            "Tally Ho!",
        };

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {

    }

    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            StartCoroutine(ShowDialogue());
        }
    }
    IEnumerator ShowDialogue()
    {
        for (int i = 0; i < dialogues.Length; i++)
        {
            dialogueText.text = dialogues[i];
            //dialogueText.text = dialogues[0];
            //dialogueText.text = ;I'm not sure this is my spin class!";

            //second time
            //dialogueText.text = dialogues[1];
            //dialogueText.text = "But maybe you can give me a workout!";

            //third time
            //dialogueText.text = dialogues[2];
            //dialogueText.text = "Tally Ho!";

            yield return new WaitForSeconds(2f);
        }
        dialogueText.text = "";
    }

}
### Dialogue3
using UnityEngine;
using TMPro;
using System.Collections;

public class Enemy3Dialogue : MonoBehaviour
{

    public TextMeshProUGUI dialogueText;

    public string[] dialogues =
    {
            "We will be your doom!",
            "... I think.",
            "STOP TRYING TO CONFUSE ME!?!",
        };

    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {

    }

    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            StartCoroutine(ShowDialogue());
        }
    }
    IEnumerator ShowDialogue()
    {
        for (int i = 0; i < dialogues.Length; i++)
        {
            dialogueText.text = dialogues[i];
            //dialogueText.text = dialogues[0];
            //dialogueText.text = ;We will be your doom!";

            //second time
            //dialogueText.text = dialogues[1];
            //dialogueText.text = "... I think..";

            //third time
            //dialogueText.text = dialogues[2];
            //dialogueText.text = "STOP TRYING TO CONFUSE ME!?!";

            yield return new WaitForSeconds(2f);
        }
        dialogueText.text = "";
    }
}