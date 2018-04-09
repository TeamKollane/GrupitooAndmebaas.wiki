Welcome to the GrupitooAndmebaas wiki!

Logo:


java:

Määran ootamise kestvuse.


 private static int SPLASH_TIME_OUT = 4000;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_logo);

        new Handler().postDelayed(new Runnable() {
            @Override
            public void run() {
                Intent intent = new Intent(getApplicationContext(), StartActivity.class);
                startActivity(intent);
                finish();
            }
        }, SPLASH_TIME_OUT);
    }
}







Login

java.

Deklareerisin muutujad

  EditText epost, salasõna;
    Button btn_login;
    TextView registreeri, unustatud, katse;

 Luban parooli sisestada ainult 3 korda. Seejärel deklareerisin välja firebaseAuth ja protsessi edenemisdialoogi.

    int loendaja = 3;
    private FirebaseAuth firebaseAuth;
    private ProgressDialog progressDialog;

  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_login);

Seejärel määran, kust programm leiab üles meie tegurid, mille ma deklaleerisin.

        epost = findViewById(R.id.epost);
        salasõna = findViewById(R.id.password);
        btn_login = findViewById(R.id.btnlogin);
        registreeri = findViewById(R.id.registreeri);
        unustatud = findViewById(R.id.unustatud);
        katse = findViewById(R.id.katse);

Inistialiseerisin FirebaseAuthi ja määran uue programmi edenemise.

        firebaseAuth = FirebaseAuth.getInstance();
        progressDialog = new ProgressDialog(this);


Soovitatav viis praeguse kasutaja saamiseks on getCurrentUseri meetodi helistamine. Kui ükski kasutaja pole sisse logitud, siis getCurrentUser tagastab nulli. Kui kasutaja on olemas ja hakkad sisse logima siis login activity lõpetab tegevuse ja käivitab profiili activity.

        FirebaseUser kasutaja = firebaseAuth.getCurrentUser();
        if (kasutaja != null){
            finish();
            startActivity(new Intent(LoginActivity.this, UserProfileActivity.class));
        }


Nuppule logi sisse kirjutame tegevuse. Kui on olemas kasutajanimi ja parool siis nupule vajutades valideeritkse andmed firebasest läbi ja kui korras suunatakse sind kasutaja profiili activityle.

        btn_login.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                valideeri (epost.getText().toString(), salasõna.getText().toString());
            }
        });

Kui vajutame registreerimis tekstile, siis suunatakse meid login activityst registreerimis activitisse, kust saame omale luua uue kasutaja.

        registreeri.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent registreerimine = new Intent(LoginActivity.this, RegisterActivity.class);
                startActivity(registreerimine);

            }
        });

Kui vajutame parool unustatud tekstile, siis suunatakse meid login activityst parooli activitysse, kust saame endale meili peale küsida uue parooli.

        unustatud.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent unustatud_sala = new Intent(LoginActivity.this, PasswordActivity.class);
                startActivity(unustatud_sala);
            }
        });

    }

Loon valideerimis meetodi koos protsessi kulgemisega. Kui hakatakse valideerima eposti ja salasõna siis progress dialoog annab märku, et kas läheb aega või siis on midagi valesti või siis on kõik korras. Selleks tuleb määrata, et logitakse sisse kasutaja ja parooliga.


    private void valideeri (String epost, String salasõna){
        progressDialog.setMessage("Andmete edastamisega läheb aega, palun kannatust!");
        progressDialog.show();
        firebaseAuth.signInWithEmailAndPassword(epost, salasõna).addOnCompleteListener(new OnCompleteListener<AuthResult>() {

Kui kõik on korras, lastakse sind järgmisele activityle ja tuleb teade, et kontrolllida epost emaili kinnituseks. Kui aga on midagi muud tuleb teade, et sisselogimine ebaõnnestus ja programm hakkab lugema katseid palju on jäänud veel võimalusi parooli sisestada. Kui loendaja jõuab nulli siis nupp logi sisse blokeeritakse ära ja ilmub teade, et võtaksid ühendust administratoriga.

            @Override
            public void onComplete(@NonNull Task<AuthResult> task) {
                if (task.isSuccessful()){
                    progressDialog.dismiss();
                    kontrolliEposti();
                }
                else {
                    teade("Sisselogimine ebaõnnestus!");
                    if (loendaja < 3){
                        katse.setText("Katseid on jäänud veel" + String.valueOf(loendaja));
                    }
                    if (loendaja == 0){
                        btn_login.setEnabled(false);
                        katse.setText("Võta ühendust administraatoriga");
                    }
                }
            }
        });

    }


Kinnitus eposti. Võetakse hetkelise kasutaja andmed ja talle saadetakse automaatselt registreerides kinnitus email. Kui programm saadab emaili ära ja see kinnitatakse siis suunatakse kasutaja automaatselt kasutaja profiili activitysse, kui kasutaja pole emaili kinnitanud siis saadetakse teade, et see tuleb ära teha.

    private void kontrolliEposti(){
        FirebaseUser firebaseUser = firebaseAuth.getInstance().getCurrentUser();
        boolean epostiKontroll = firebaseUser.isEmailVerified();
        if (epostiKontroll){
            finish();
            startActivity(new Intent(LoginActivity.this, UserProfileActivity.class));
        }
        else {
            teade ("Kinnitage oma eposti aadress!");
        }
    }
    public void teade(String message){
        Toast.makeText(this, message, Toast.LENGTH_SHORT).show();
    }
}

Registreeri:

java;

Deklareerin muutujad.

  EditText eesNimi, pereNimi, epost, salasõna;
    Button btnregister, btn_pilt;

Muutujad firebase autendimise jaoks.
    private FirebaseAuth firebaseAuth;

Protsessi edenemine
    private ProgressDialog progressDialog;

Muutujad, mida kasutan valideerimises.
  
    private String _eesnimi;
    private String _perenimi;
    private String _epost;
    private String _salasõna;

 @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_register);

Seejärel määran, kust programm leiab üles meie tegurid, mille ma deklaleerisin.

        profiiliPilt = findViewById(R.id.profile_pic);
        btn_pilt = findViewById(R.id.btnlisa);
        eesNimi = findViewById(R.id.eesNimi);
        perekonaNimi = findViewById(R.id.pereNimi);
        epost = findViewById(R.id.epost);
        salasõna = findViewById(R.id.password);
        btnregister = findViewById(R.id.btnRegister);

Deklareerisin protsessi edenemisdialoogi.

        progressDialog = new ProgressDialog(this);


Tagastab selle klassi eksemplari, mis vastab antud FirebaseAppi eksemplarile.

        firebaseAuth = FirebaseAuth.getInstance();

Salvestab sisestatud andmed firebase

 storageReference = FirebaseStorage.getInstance().getReference();

Kirjutan lisa pildi nupule tegevuse. Kui nupule vajutada, käivitub automaatselt telefoni enda kaamera.

 btn_pilt.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent pilt = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
                startActivityForResult(pilt,CAMERA_REQUEST_CODE);

Kirjutan registreeri nupule tegevuse. Kui sellele klikata siis programm laeb sinu antud väärtused (epost, salasõna) andmebaasi  ja loob kasutaja kuhu saad sisse logida eposti ja parooliga. Kui tegevusega läheb aega kuvatakse teade, et läheb aega ja palun kannatust, kui registreerimine on edukas nõuab programm eposti kinnitust kui registreerimine ei ole olnud edukas siis tunnistab FirebaseAuth kasutaja kehtetuks.

        btnregister.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if (valideeri()){
                    String k_epost = epost.getText().toString().trim();
                    String k_salasõna = salasõna.getText().toString().trim();
                    firebaseAuth.createUserWithEmailAndPassword(k_epost, k_salasõna).addOnCompleteListener(new OnCompleteListener<AuthResult>() {
                        @Override
                        public void onComplete(@NonNull Task<AuthResult> task) {
                            if (task.isSuccessful()){
                                progressDialog.setMessage("Andmete edastamisega läheb aega," + "Palun kannatust!");
                                progressDialog.show();
                                saadaEpostiKinnitus();
                            }
                            else {
                                if (task.getException()instanceof FirebaseAuthInvalidUserException){}
                            }
                        }
                    });
                }

            }
        });
    }

Kui pilt tehtud, siis saame valida enda tehtud pildi profiilipildiks ja programm salvestab selle pildi firebase.

 @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (requestCode == CAMERA_REQUEST_CODE && resultCode == RESULT_OK && data != null){
            Bitmap bitmap =(Bitmap)data.getExtras().get("data");
            profiiliPilt.setImageBitmap(bitmap);

Üleslaadimis protsess.

 private void pildiUpload(){
        progressDialog.setMessage("Pildi üleslaadimine");
        progressDialog.show();
        StorageReference pathReference = storageReference.child("pildid/profiiliPilt.jpg");
        profiiliPilt.setDrawingCacheEnabled(true);
        profiiliPilt.buildDrawingCache();
        Bitmap bitmap = profiiliPilt.getDrawingCache();
        ByteArrayOutputStream baitOS = new ByteArrayOutputStream();
        bitmap.compress(Bitmap.CompressFormat.JPEG, 100, baitOS);
        byte[] data = baitOS.toByteArray();
        UploadTask uploadTask = pathReference.putBytes(data);
        uploadTask.addOnSuccessListener(new OnSuccessListener<UploadTask.TaskSnapshot>() {

Pildile määratakse url.
            @Override
            public void onSuccess(UploadTask.TaskSnapshot taskSnapshot) {
                taskSnapshot.getMetadata();
                Uri downloadUrl = taskSnapshot.getDownloadUrl();
                Picasso.get().load(downloadUrl).fit().centerCrop().into(profiiliPilt);
                progressDialog.dismiss();
            }
        }).addOnFailureListener(new OnFailureListener() {
            @Override
            public void onFailure(@NonNull Exception e) {
                teade("Pilti ei laetud ülesse");
            }
        });
    }

Valideeri meetod kontrollib kas kõik väljad on täidetud või mitte ja kui ei ole siis lööb ette teade, et kõik väljad tuleb täita. Kui kõik on korras tagastab see tulemuse.


    private boolean valideeri(){
        boolean tulemus = false;
        _eesnimi = eesNimi.getText().toString();
        _perenimi = pereNimi.getText().toString();
        _epost = epost.getText().toString();
        _salasõna = salasõna.getText().toString();

        if (_eesnimi.isEmpty() || _perenimi.isEmpty() || _epost.isEmpty() || _salasõna.isEmpty()){
            teade("Täida kõik väljad!");
        }
        else {
            tulemus = true;
        }
        return tulemus;
    }

Kui väljad täidetud salvestatakse Firebase sinu andmed ja luuakse konto, kui see on olnud edukas saadetakse sulle emaili kinnitus ning viib su tagasi sisse logimislehele, kui ei õnnestunud kuvatakse ka vastav teade.

    private void saadaEpostiKinnitus(){
        FirebaseUser firebaseUser = firebaseAuth.getCurrentUser();
        if (firebaseUser != null){
            firebaseUser.sendEmailVerification().addOnCompleteListener(new OnCompleteListener<Void>() {
                @Override
                public void onComplete(@NonNull Task<Void> task) {
                    if (task.isSuccessful()){
                        saadaKasutajaAndmed();
                        teade("Registreerimine õnnestus, teile saadeti kinnitus email!");
                        finish();
                        firebaseAuth.signOut(); 
                        startActivity(new Intent(RegisterActivity.this, LoginActivity.class));
                    }
                    else {
                        teade("Kinnitus emaili ei saadetud!");
                    }

                }


            });
        }
    }

Kirjutan meetodi teatele, et kui soovin saada teadet siis kuvab see programmis mulle Toast aknana.

    public void teade(String message){
        Toast.makeText(this, message, Toast.LENGTH_SHORT).show();
    }

Kirjutan meetodi saadaKasutajaAndmed. Andmed lähevad firebase ning loob uue kasutaja ning ka profiili kus on nime, perekonnanime kohal väärtused, mis võetakse firebasest, kui kasutaja oma kasutajanime ja prooliga sisselogib.

    private void saadaKasutajaAndmed() {
        FirebaseDatabase firebaseDatabase = FirebaseDatabase.getInstance();
        DatabaseReference databaseReference = firebaseDatabase.getReference(firebaseAuth.getUid());
        UserProfileData userProfileData = new UserProfileData(_eesnimi, _perenimi, _epost);
        databaseReference.setValue(userProfileData);
    }
}

Password:

Java;


Deklareerin muutujad.

 EditText salasõnaEpost;
    Button lähtestaParool;
    FirebaseAuth firebaseAuth;


Seejärel määran, kust programm leiab üles meie tegurid, mille ma deklaleerisin.


        salasõnaEpost = findViewById(R.id.epost);
        lähtestaParool = findViewById(R.id.lähtesta);
        firebaseAuth = firebaseAuth.getInstance();

Kirjutan nupule lähetasta tegevuse. Kui ma klikkan nupule ja editext kast on tühi, kuvatakse teade, et ma sisestasksin oma emaili. Kui ma olen oma emaili sisestanud ja vajutan nuppu siis firebase saadab sellele emailile mulle uue parooli ja käivitab activity login. Kui email on valesti trükitud siis kuvatakse teade, et midagi läks valesti. Emaili õigsust kontrollib programm firebasesist.

        lähtestaParool.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String kasutajaEpost = salasõnaEpost.getText().toString().trim();
                if (kasutajaEpost.equals("")){
                    teade("Palun sisestage oma eposti aadress!");
                }
                else {
                    firebaseAuth.sendPasswordResetEmail(kasutajaEpost).addOnCompleteListener(new OnCompleteListener<Void>() {
                        @Override
                        public void onComplete(@NonNull Task<Void> task) {
                            if (task.isSuccessful()){
                                teade("Salasõna saadeti emaili!");
                                finish();
                                startActivity(new Intent(PasswordActivity.this, LoginActivity.class));
                            }
                            else {
                                teade("Emaili saatmine ebaõnnestus!");
                            }
                        }
                    });
                }
            }
        });
    }

Kirjutan meetodi teatele, et kui soovin saada teadet siis kuvab see programmis mulle Toast aknana.

    public void teade(String message){
        Toast.makeText(this, message, Toast.LENGTH_SHORT).show();
    }
}

UserProfile activity:

java;

public class UserProfileActivity extends AppCompatActivity {

Deklareerin muutujad.

    TextView profiil_eesnimi, profiil_perekonnanimi, profiil_epost;
    FirebaseAuth firebaseAuth;
    FirebaseDatabase firebaseDatabase;


Annan muutujatele väärtuse.

        profiil_eesnimi= findViewById(R.id.profileEesnimi);
        profiil_perekonnanimi = findViewById(R.id.profilePerenimi);
        profiil_epost = findViewById(R.id.profileEpost);
        firebaseAuth = FirebaseAuth.getInstance();
        firebaseDatabase = FirebaseDatabase.getInstance();

Saame firebase userid andmed kätte.

        DatabaseReference databaseReference = firebaseDatabase.getReference(firebaseAuth.getCurrentUser().getUid());


        databaseReference.addValueEventListener(new ValueEventListener() {

Määran kust programm võtab andmeid, et täita väljad tekstiga. Selle kasutaja andmed võetakse andmebaasist, nii pilt, nimi, perekonnanimi ja epost.
            @Override
            public void onDataChange(DataSnapshot dataSnapshot) {
                UserProfileData userProfileData = dataSnapshot.getValue(UserProfileData.class);
                profiil_eesnimi.setText(userProfileData.getEesNimi());
                profiil_perekonnanimi.setText(userProfileData.getPereNimi());
                profiil_epost.setText(userProfileData.getEpost());

            }

Kirjutab konkreetse errori.

            @Override
            public void onCancelled(DatabaseError databaseError) {
                
                Toast.makeText(UserProfileActivity.this, databaseError.getCode(), Toast.LENGTH_SHORT).show();

            }
        });


    }
}











