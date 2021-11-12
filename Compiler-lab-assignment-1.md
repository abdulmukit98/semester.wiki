
    #include <stdio.h>
    #include <iostream>
    #include <algorithm>
    #include <vector>
    using namespace std;
        /*
         * alphabet a, b, c.
         *
         * Zero or more a(bc)*de
         * One or more a(bc)+de
         * Once or not at all a(bc)?de
         * Character classes [a-m]*
         * Negation of character classes [^aeiou]
         * Exactly N times [^aeiou]{6}
         *
         */
        bool first(string s);
        bool second(string s);
        bool third(string s);
        bool fourth(string s);
        bool fifth(string s);
        bool sixth(string s);

    int main() {

        printf("Choose pattern.\n"
                 "1.\t a(bc)*de\n"
                 "2.\t a(bc)+de\n"
                 "3.\t a(bc)?de\n"
                 "4.\t [a-m]*\n"
                 "5.\t [^aeiou]\n"
                 "6.\t [^aeiou]{6}\n\n");

        int d; cin>>d;
        printf("Enter string: ");
        string s;
        cin>>s;

        bool matched = false;
        switch (d) {
            case 1:
                matched = first(s);
                break;

            case 2:
                matched = second(s);
                break;

            case 3:
                matched = third(s);
                break;
            case 4:
                matched = fourth(s);
                break;
            case 5:
                matched = fifth(s);
                break;
            case 6:
                matched = sixth(s);
        }

        if (matched)
            cout<<"Pattern match"<< endl;
        else cout<<"Pattern not match" <<endl;


        return 0;
    }

    //a(bc)*de
    bool first(string s)
    {
        int n = s.length();
        if (n<3) return false;

        if (n==3 && s[0]=='a'&& s[1]=='d'&& s[2]=='e')
            return true;

        else if (n>3 && n%2==0) return false;

        else if (n>3 && n%2==1 && s[0]=='a' && s[n-2]=='d' && s[n-1]=='e'){
            for (int i = 1; i <= n-3; i=i+2) {
                if (s[i]=='b' && s[i+1]=='c')
                    continue;
                else return false;
            }
            return true;
        }

        else return false;

    }



    //a(bc)+de
    bool second(string s)
    {
        int n = s.length();
        if (n<5) return false;

        if (n==5 && s[0]=='a'&& s[1]=='b'&& s[2]=='c' &&s[3]=='d' && s[4]=='e')
            return true;

        else if (n>5 && n%2==0) return false;

        else if (n>5 && n%2==1 && s[0]=='a' && s[n-2]=='d' && s[n-1]=='e'){
            for (int i = 1; i <= n-3; i=i+2) {
                if (s[i]=='b' && s[i+1]=='c')
                    continue;
                else return false;
            }
            return true;
        }

        else return false;

    }

    //a(bc)?de
    bool third(string s)
    {
        int n = s.length();
        if (n==3 && s[0]=='a' && s[1]=='d' && s[2]=='e') return true;

        else if (n==5 && s[0]=='a'&& s[1]=='b'&& s[2]=='c' &&s[3]=='d' && s[4]=='e')
            return true;

        else return false;

    }

    //[a-m]*
    // 'a' = 97 && 'm' =109
    bool fourth(string s)
    {
        int n = s.length();

        for (int i = 0; i <= n-1; ++i) {
            if (s[i]>='a' && s[i]<='m')
                continue;

            else return false;
        }

        return true;
    }

    //[^aeiou]
    bool fifth(string s)
    {
        int n = s.length();
        for (int i = 0; i <= n-1; ++i) {
            if (s[i]=='a'|| s[i]=='e' || s[i]=='i' || s[i]=='o' || s[i]=='u')
                return false;
        }
        return true;
    }

    //[^aeiou]{6}
    bool sixth(string s)
    {
        int l = s.length();
        if (l!=6) return false;
        else if (fifth(s))
            return true;

        return false;
    }