Welcome to the cockatoo_chain wiki!


## GCP Service Account creation for ADS
If you decide to use service account to call the API, you can follow the steps below:
- Create your project space
  - Go to Google Cloud, login with your account (sign up if you don't have one.)
  - Create your first project (e.g., My First Project) and you probably need to configure the payment method. <br>
    <img alt="image" src="https://github.com/user-attachments/assets/030cf233-21e0-4025-8682-ddb42bb88b54" />
  - Make sure you are in the correct project: you can check where you are by looking at the top left corner (as shown in the previous screenshot).

- Add API services to your project
  - Click on the Navigation Menu, then choose "APIs & Services" &rarr; Library <br>
    <img width="370" height="66" alt="image" src="https://github.com/user-attachments/assets/31442aaf-9d01-4dc0-8377-ab84249c93d2" /> <br>
    <img height=50% alt="image" src="https://github.com/user-attachments/assets/5298f234-045c-45df-b70c-881d8319dbcc" />
  - Then in the search bar, search which API services in the project that you wish to activate, only then theses services can be used inside your project. In our example, we search for "speech", and find the following 4 results. Then if the project is to build a end to end conversation chatbot with user, then we can activate "speech to text" and "text to speech", as shown below.
    <img alt="image" src="https://github.com/user-attachments/assets/a96381cd-f594-4c64-ac25-2fb50192b973" /> <br>
    <img width="662" height="306" alt="image" src="https://github.com/user-attachments/assets/11c97d8d-cd9e-4f52-976f-57f9a366ed5e" /> <br>
    <img width="662" height="306" alt="image" src="https://github.com/user-attachments/assets/09c2532e-b7ba-4841-8b47-db50849bbf2d" />

- Create service account for credentials access
  - Now, we need to create a service account, so go back to navigation bar, and choose "IAM & Admin" &rarr; "Service Account". <br>
    <img width="488" height="924" alt="image" src="https://github.com/user-attachments/assets/01cd205b-116a-493b-a651-3f6339ea40e3" />
  - Click "Create Service Account" button shown at the top of the subpage, and then you will be requested to fill in the step 1 information, as shown below. For your reference, we have filled in some info for your to better understand the meaning of each field. <br>
    <img width="745" height="593" alt="image" src="https://github.com/user-attachments/assets/6eac3420-3515-4171-8c39-8be91bff6ce4" />
  - Click on "Createe & Continue" to proceed to step 2. In order for the service account to use the enabled APIs inside the project, we need to give a role to it. This is requested as told by the [doc](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment#service-account) that "You must have the Service Account Token Creator (roles/iam.serviceAccountTokenCreator) IAM role on the service account you are impersonating." This is what we are going to do: click in the Role field, and in the filter search for "service account token creator", then select the right role. <br>
    <img width="789" height="621" alt="image" src="https://github.com/user-attachments/assets/a862aa0a-86ed-4725-9d31-631fc823ab31" /> 
  - We don't need "Principals with access", so we can skip it by directly clicking on "Done". <br>
    <img width="719" height="452" alt="image" src="https://github.com/user-attachments/assets/e4ccb61b-0fe3-49d2-8f86-caf13d472e68" />
  - You will see that a new service account has been created, as shown in the screenshot below. <br>
    <img alt="image" src="https://github.com/user-attachments/assets/8149ba57-ef98-4e9e-9501-5729cacaaeca" />

- Now we need to download the json credential file so that the python script at your local environment can get access to GCP APIs in your project.
  - Click on the service account email link (the blue color shown in previous screenshot), then click on the tab "Key" &rarr; "Add Key" &rarr; "Create New Key". <br>
    <img alt="image" src="https://github.com/user-attachments/assets/20c61db7-aa13-4a38-9fd7-85dae2fb9805" />
  - In the pop-up window, choose JSON &rarr; "Create" &rarr; download the json file. <br>
    <img width="557" height="333" alt="image" src="https://github.com/user-attachments/assets/dff5cd21-b2af-433b-b9a3-fb73c47f1232" />
  - Put your json file to your local folder for easy management. In our example we choose to put it under the "~/.gcp/<file_name.json>" where `~` means the home directory and the file name is the default name created by google, like "<project_id>-2620cbcc963b.json". <br>
    <img width="557" height="333" alt="image" src="https://github.com/user-attachments/assets/be6de2bb-bde6-401e-83ef-21d64eca5ae8" />

- Test the python to access APIs
  - Now it is time to verify if we can properly call the API services from the local python script via access to the .json file.
  - For Google Speech-to-Text API, I use the following code to verify the connection:
    ```python
    import os
    from google.cloud import speech

    os.environ["GOOGLE_APPLICATION_CREDENTIALS"] = "<path-to-your-json-file>"

    def speech_to_text(
        config: speech.RecognitionConfig,
        audio: speech.RecognitionAudio,
    ) -> speech.RecognizeResponse:
        client = speech.SpeechClient()
        # Synchronous speech recognition request
        response = client.recognize(config=config, audio=audio)
        return response

    def print_response(response: speech.RecognizeResponse):
        for result in response.results:
            print_result(result)

    def print_result(result: speech.SpeechRecognitionResult, show_timestamp: bool = True):
        best_alternative = result.alternatives[0]
        print("-" * 80)
        print(f"language_code: {result.language_code}")
        print(f"transcript:    {best_alternative.transcript}")
        print(f"confidence:    {best_alternative.confidence:.0%}")

        # timestamp
        if show_timestamp:
            print("-" * 80)
            # needs enable_word_time_offsets = True in config.
            for word in best_alternative.words:
                start_s = word.start_time.total_seconds()
                end_s = word.end_time.total_seconds()
                print(f"{start_s:>7.3f} | {end_s:>7.3f} | {word.word}")

    if __name__ == "__main__":
        config = speech.RecognitionConfig(
            language_code="fr-FR",
            enable_automatic_punctuation=True,
            enable_word_time_offsets=True,
        )
        audio = speech.RecognitionAudio(
            uri="gs://cloud-samples-data/speech/corbeau_renard.flac",
        )

        response = speech_to_text(config, audio)
        print_response(response)
    ```
    ```bash
    Output:
    --------------------------------------------------------------------------------
    language_code: fr-fr
    transcript:    Maître corbeau sur un arbre perché tenait en son bec un fromage maître Renard par l'odeur alléché lui tint à peu près ce langage et bonjour monsieur du corbeau.
    confidence:    90%
    --------------------------------------------------------------------------------
      0.000 |   0.800 | Maître
      0.800 |   1.200 | corbeau
      1.200 |   1.400 | sur
      1.400 |   1.600 | un
      1.600 |   1.800 | arbre
      1.800 |   2.200 | perché
      2.200 |   3.000 | tenait
      3.000 |   3.300 | en
      3.300 |   3.400 | son
      3.400 |   3.600 | bec
      3.600 |   3.800 | un
      3.800 |   4.000 | fromage
      4.000 |   5.500 | maître
      5.500 |   5.800 | Renard
      5.800 |   6.400 | par
      6.400 |   6.700 | l'odeur
      6.700 |   7.300 | alléché
      7.300 |   8.000 | lui
      8.000 |   8.300 | tint
      8.300 |   8.600 | à
      8.600 |   8.700 | peu
      8.700 |   8.700 | près
      8.700 |   9.200 | ce
      9.200 |   9.400 | langage
      9.400 |  10.300 | et
     10.300 |  10.900 | bonjour
     10.900 |  11.400 | monsieur
     11.400 |  11.800 | du
     11.800 |  12.100 | corbeau.
    ```
    - For Google Text-to-Speech API, I use the following code to verify the connection:
      ```python
      import os
      from google.cloud import speech

      os.environ["GOOGLE_APPLICATION_CREDENTIALS"] = "<path-to-your-json-file>"

      from typing import Sequence
      import google.cloud.texttospeech as tts
    
      def unique_languages_from_voices(voices: Sequence[tts.Voice]):
          language_set = set()
          for voice in voices:
              for language_code in voice.language_codes:
                  language_set.add(language_code)
          return language_set
    
    
      def list_languages():
          client = tts.TextToSpeechClient()
          response = client.list_voices()
          languages = unique_languages_from_voices(response.voices)
    
          print(f" Languages: {len(languages)} ".center(60, "-"))
          for i, language in enumerate(sorted(languages)):
              print(f"{language:>10}", end="\n" if i % 5 == 4 else "")
    
      list_languages()
      ```
      ```bash
      Output:
      ---------------------- Languages: 63 -----------------------
           af-ZA     am-ET     ar-XA     bg-BG     bn-IN
           ca-ES    cmn-CN    cmn-TW     cs-CZ     da-DK
           de-DE     el-GR     en-AU     en-GB     en-IN
           en-US     es-ES     es-US     et-EE     eu-ES
           fi-FI    fil-PH     fr-CA     fr-FR     gl-ES
           gu-IN     he-IL     hi-IN     hr-HR     hu-HU
           id-ID     is-IS     it-IT     ja-JP     kn-IN
           ko-KR     lt-LT     lv-LV     ml-IN     mr-IN
           ms-MY     nb-NO     nl-BE     nl-NL     pa-IN
           pl-PL     pt-BR     pt-PT     ro-RO     ru-RU
           sk-SK     sl-SI     sr-RS     sv-SE     sw-KE
           ta-IN     te-IN     th-TH     tr-TR     uk-UA
           ur-IN     vi-VN    yue-HK
      ```
      If you can successfully get the output without encountering errors, then congratulations you have set up your service account credentials correctly!





